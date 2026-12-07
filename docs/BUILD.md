# 构建说明

## 环境

| 项目 | 要求 |
| --- | --- |
| JDK | 17 |
| Android SDK | platform `android-34`、build-tools `34.0.0` |

`build.sh` 默认读取环境变量 `JAVA_HOME`、`ANDROID_HOME` / `ANDROID_SDK_ROOT`；未设置时回退到 `/home/user/jdk17` 与 `/home/user/android-sdk`。build-tools 与 platform 目录会自动选取已安装的版本。

## 步骤

```bash
export JAVA_HOME=/path/to/jdk17
export ANDROID_HOME=/path/to/android-sdk
bash build.sh
```

1. `aapt2 compile` 编译 `app/src/main/res`
2. `aapt2 link` 生成 base.apk（写入 versionCode / versionName）
3. `javac -source 8 -target 8 -classpath android.jar` 编译全部 Java 源
4. `d8` 转 dex，`zip` 打入 base.apk
5. `zipalign` + `apksigner` 签名，输出 `LightForge.apk`

## 发版流程

1. 改 `build.sh` 里的 `--version-code` / `--version-name`，并同步 `MainActivity.showAbout()` 文案（版本号已改为从 PackageManager 读取，无需手改）
2. 构建并校验：`aapt2 dump badging LightForge.apk`、`apksigner verify LightForge.apk`
3. 上传 APK 得到直链，回写仓库根目录 `update.json`：`versionCode` / `versionName` / `apkUrl` / `size` / `sha256` / `notes`
4. 应用内「检查更新」读取该清单，`versionCode` 更大即提示升级

## 签名

首次构建会自动用 `keytool` 生成 `keystore.jks`（alias `lightforge`）。正式发布请替换为自己的密钥，且不要将 keystore 提交到仓库。

## 已知编译坑

- 不能使用 `-bootclasspath android.jar`：JDK 17 下会缺 `LambdaMetafactory`，必须改用 `-classpath`
- `MainActivity.dp()` 返回 `int`，不要改成 float
- `ColorMatrix.getArray()` 无参数

## 校验

```bash
$ANDROID_HOME/build-tools/34.0.0/aapt2 dump badging LightForge.apk | head -3
$ANDROID_HOME/build-tools/34.0.0/apksigner verify LightForge.apk
```
