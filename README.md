# 光影工坊 LightForge

安卓图层化照片编辑器，功能对标 Photoshop 的核心工作流。纯 Java 手写，无 Gradle、无 AndroidX、无任何第三方库，单 Activity 全代码构建 UI。

支持手机与安卓手表（240×320 小屏专项适配），界面边距可调。所有图片处理均在设备本地完成，不上传任何图片。

**安装包 133 KB**（R8 压缩 + WebP 图标，功能未做任何删除）。

## 下载

| 版本 | 安装包 | 体积 | SHA256 |
| --- | --- | --- | --- |
| 3.13 | [下载](https://aka.doubaocdn.com/s/Cv5WpV3t9U) | 136,006 B | `84cc11f138d9f3cf7e7e3456377db12ceb52cef0d687e00552ed94b75de49339` |
| 3.12 | [下载](https://aka.doubaocdn.com/s/D0DRtRPIRg) | 254,785 B | `70b76203f1e72c654520c0af429aff03b67d78d0cec0e77394e7877956538d77` |

源码包（解压后 `bash build.sh` 直接重建）：https://aka.doubaocdn.com/s/hdhGlHnEUs

> GitHub 只能存文本，安装包与源码 zip 以直链形式提供；仓库内 `update.json` 为应用内检查更新读取的版本清单，每次发版同步更新。

## 功能

- **图层**：多图层、10 种混合模式、不透明度（0–100% 滑杆 + 快捷档）、蒙版、图层样式（投影 / 描边 / 外发光）、复制、上下移动、向下合并、渐变与纯色填充层
- **调整**：15 项基础调整（亮度、对比、曝光、饱和度、色温、色调、高光、阴影、锐化、模糊、暗角、颗粒等）+ 曲线（RGB 四通道 + 直方图）、色阶、分色 HSL、色彩平衡、分离色调、黑白混合、清晰度、人像磨皮、美白红润
- **特效**：动感 / 径向 / 移轴模糊、光晕、漏光、色差、色调分离、像素化、反相、星芒、浮雕、油画、二值化、双色渐变映射、镜像、去雾、降噪、风格化（素描 / 卡通 / 版画）、局部色彩、自动色调 / 自动白平衡、拉直旋转、形状蒙版
- **预设**：44 组，可调强度
- **画笔**：软硬笔 / 方头笔、橡皮、马赛克、局部模糊、仿制图章、减淡、加深、红眼修复、锐化，可调大小、透明度、硬度
- **文字**：整体样式（字体、描边、底板、对齐、字距行距）+ **富文本**：同一段文字按字符区间单独设加粗 / 斜体 / 衬线 / 下划线、颜色、字号倍率
- **图形**：12 种矢量形状、表情贴纸
- **颜色**：所有取色处均可按 R / G / B 数值精调（0–255 滑杆 + `#RRGGBB` 实时预览 + 22 色快捷色板）
- **变换与裁剪**：裁剪（1:1 / 4:3 / 3:2 / 16:9 / 9:16 比例锁）、旋转、翻转、自由变换、非等比拉伸、元素大小（精确宽高 / 等比锁 / 居中 / 适配画布）
- **画布与尺寸**：自定义分辨率 16–8000 px、背景色、构图网格、适应窗口、轻点图片收起 / 展开操作栏、整幅图像重采样（25%–200%，所有图层同步缩放）
- **界面边距**：50%–250% 可调，只改留白不改控件尺寸，紧凑 / 标准 / 宽松 / 极宽一键预设，记忆在本地
- **导出**：JPG / PNG / WEBP / BMP / TIFF / GIF，可调质量、长边、画框、水印；GIF 可保留动画
- **其他**：20 步撤销重做与历史面板、检查更新

## 体积优化（3.13）

- 安装包 254,785 B → 136,006 B（−46.6%），功能零删减
- `javac -g:none` 去掉调试信息；`d8` dex 以 `zip -9` 重新压缩
- 用 SDK 自带 `r8.jar` 做 shrink + obfuscate（`proguard.txt`）：未引用代码剔除、内部类合并、类名重命名为短名，`-repackageclasses` 合并包名；唯一入口 `MainActivity` 以 `-keep` 保留
- 启动图标由 5 档 PNG（114 KB）改 5 档 WebP（15 KB）
- 回退开关：`NO_SHRINK=1 bash build.sh` 跳过 R8，改用 d8 不压缩构建

## 新特效说明

- **浮雕**：左上与右下亮度差做灰色浮雕，强度控制与原图的混合比例
- **油画**：邻域亮度分 6 级，取像素最多的那一级平均色，半径随强度加宽
- **二值化**：亮度 50% 为界，亮白暗黑，强度做混合
- **渐变映射**：暗部 / 亮部各取一色按亮度插值，强度 0 时不生效

## 界面边距用法

菜单 →「界面边距」：拖滑杆或点预设，实时显示百分比与画布留边 dp；点「应用」后整套界面按新边距重建，文档、图层、撤销历史都保留；「恢复默认」回到 100%。常量入口为 `Ui.MARGIN`，布局内的边距调用统一走 `MainActivity.mp()`，画布留边在 `CanvasView.fitView()` 里读同一个系数。

## 图像尺寸用法

菜单 →「图像尺寸」：填宽 / 高，改宽度会按原比例换算高度；选 25%–200% 预设直接套比例；点「重采样」后位图重采样、蒙版与坐标按比例缩放，文字按新字号重新渲染，形状按比例放大，单边上限 6000 px。

## 富文本用法

文字面板 → 颜色行下方「富文本」：填起止字（含首不含尾），选粗 / 斜 / 衬线 / 下划线，可指定颜色并调字号倍率（60–200%），点「应用」。同一段文字可叠加多个区间；「清除区间」「清空全部」可回退，均入撤销历史。文字改短后越界区间自动裁剪。

## 小屏适配

- 顶栏高度封顶屏高 15%，工具栏 20%，图标与字号随栏高缩放
- 画布适应边距取 `min(28dp × 边距系数, 短边 × min(18%, 5% × 边距系数))`，240×320 下图片可占满宽度
- 轻点图片收起底部操作栏与面板，再点一下恢复，画布自动重新适应
- 面板改为浮层，高度上限屏高 44%，内部可滚动；对话框统一包 ScrollView

## 格式支持

输入 12 种：JPG、PNG、WEBP、GIF（动图）、BMP、HEIC、HEIF、AVIF、ICO、TGA、TIFF、PSD、PPM。GIF、BMP、TGA、ICO、TIFF、PSD、PPM 为自研解码器（含 LZW / Deflate / PackBits / RLE 与多帧处置方式）。输出 6 种（详见 [docs/FORMATS.md](docs/FORMATS.md)）。

## 检查更新

菜单与「关于」页均可触发：读取本仓 `update.json`（GitHub Contents API，失败回退 raw 直链），比对 `versionCode`，有新版本时展示版本号、安装包大小与更新内容，经系统下载器下载后拉起安装；未授权「安装未知应用」时自动跳转系统设置。图片处理不联网。

## 构建

```bash
export JAVA_HOME=/path/to/jdk17
export ANDROID_HOME=/path/to/android-sdk
bash build.sh            # R8 压缩构建
NO_SHRINK=1 bash build.sh  # 不压缩，便于排查
```

依赖 JDK 17 + Android SDK platform 34 + build-tools 34.0.0 + cmdline-tools 里的 r8.jar，详细流程见 [docs/BUILD.md](docs/BUILD.md)。

## 目录

```
app/src/main/AndroidManifest.xml     清单，声明 INTERNET / REQUEST_INSTALL_PACKAGES
app/src/main/java/com/lightforge/photo/
  MainActivity.java   全部界面、面板、菜单、导出、更新、RGB 调色、富文本、界面边距、图层属性、重采样
  CanvasView.java     画布绘制与触摸、工具交互、适应窗口、轻点收起操作栏
  Doc.java            文档模型、图层栈、历史快照、渲染、整幅重采样
  Layer.java          图层、混合模式、蒙版、图层样式、文字 / 富文本区间 / 形状 / 动图规格
  Adjust.java         非破坏性调整参数与 LUT / 颜色矩阵 / 新特效字段
  ImageProc.java      像素管线（模糊、镜像、去雾、降噪、风格化、星芒、浮雕、油画、二值化、渐变映射）
  Presets.java        44 组预设
  ImageCodec.java     12 种格式解码、BMP / TIFF 写入（含 HEIC / AVIF 隔离分支）
  GifCodec.java       GIF 多帧解码与动画编码
  UpdateChecker.java  读取 update.json 比对版本
  Exporter.java       保存、分享、GIF 导出
  Ui.java / MiniSlider.java / IconView.java / CurveView.java  绘制与控件，Ui.MARGIN 为边距系数
app/src/main/res/     图标（WebP）与主题
build.sh              资源编译 → aapt2 link → javac → R8 → 打包 → zipalign → apksigner
proguard.txt          R8 压缩 / 混淆规则
build.sh               支持 NO_SHRINK=1 回退
docs/                 BUILD.md / FORMATS.md / CHANGELOG.md
update.json           版本清单（应用内检查更新读取）
```

## 说明

第三方个人作品，与任何商业软件无关联。分发前请自行评估在目标设备上的兼容性，手表设备建议先确认系统为 Android 8.0 以上（minSdk 24）。
