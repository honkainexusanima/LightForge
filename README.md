# 光影工坊 LightForge

安卓图层化照片编辑器，功能对标 Photoshop 的核心工作流。纯 Java 手写，无 Gradle、无 AndroidX、无任何第三方库，单 Activity 全代码构建 UI。

支持手机与安卓手表（240×320 小屏专项适配），界面边距可调。所有图片处理均在设备本地完成，不上传任何图片。

**安装包 136 KB**（R8 + zopfli + WebP 单档图标，功能未做任何删除）。

## 下载

| 版本 | 安装包 | 体积 | SHA256 |
| --- | --- | --- | --- |
| 3.26 | [下载](https://aka.doubaocdn.com/s/G6TmHl5cSx) | 139,552 B | `0eee8bf042b76a5f9edc26dff6c498371a4f2cc17dba77836e2df0cd8a6eefbd` |
| 3.25 | [下载](https://aka.doubaocdn.com/s/JKyEDgVngg) | 139,552 B | `153b5592cb2569c12856c385848fc200e4d5c43b3ce0e53c194b60d80676ae96` |
| 3.24 | [下载](https://aka.doubaocdn.com/s/DuXkj80XjK) | 135,456 B | `1f20e15659f399c3c07de2993829c833affaf76954d6fe2974976771f268bfb3` |
| 3.23 | [下载](https://aka.doubaocdn.com/s/CGmxSVpvHs) | 160,582 B | `3f86fa39a3071135c97f4a2bb7cb9755e39430ca1777e27512d7fd3d541c05a8` |

源包直链：https://aka.doubaocdn.com/s/hdhGlHnEUs

> GitHub 只能存文本，安装包以直链形式提供；`update.json` 为应用内检查更新读取的版本清单。

## 功能

- **图层**：多图层、17 种混合模式、不透明度、锁定、锁定透明像素、六向对齐、蒙版、渐变蒙版、按色抠图、选区转蒙版、图层样式（投影 / 描边 / 外发光，可拷样式 / 贴样式）、复制、上下移动、向下合并、合并所有、空白层、渐变与纯色填充层
- **选区**（第 13 个工具）：矩形 / 椭圆 / 套索 / 多边形；加选 / 减选 / 交集三种布尔运算；虚线框 + 外区压暗；羽化 0–60 px；填充、清除、裁剪画布、复制为新层、沿选区描边、转为蒙版
- **调整**：15 项基础调整 + 曲线、色阶、分色 HSL、色彩平衡、分离色调、黑白混合、清晰度、HDR 细节、磨皮、美白、白平衡吸管、直方图、提取配色
- **特效**：动感 / 径向 / 移轴模糊、光晕、漏光、色差、色调分离、像素化、反相、星芒、浮雕、油画、二值化、双色渐变映射、镜像、去雾、降噪、素描 / 卡通 / 版画、局部色彩、自动色调、渐变 ND、镜头光晕、拉直旋转、六组电影 LUT
- **预设**：44 组，可调强度
- **画笔**（13 种）：普通、马赛克、局部模糊、仿制图章、减淡、加深、红眼修复、锐化、涂抹、局部换色、液化、污点修复、喷枪
- **文字**：整体样式 + 富文本（区间粗 / 斜 / 衬线 / 下划线、颜色、字号倍率），字体族（无衬线 / 衬线 / 等宽 / 圆体 / 手写），字距 / 行距 / 对齐 / 底板 / 描边颜色 / 竖排 / 霓虹发光
- **图形**：15 种矢量形状（新增 0–48 px 外描边，白 / 黑 / 金 / 红 / RGB 五色）、表情贴纸；**颜色**：全处 RGB 精调 + 22 色板 + 最近使用 12 色
- **变换与裁剪**：裁剪比例锁、旋转、翻转、自由变换、非等比拉伸、精确尺寸、四点透视变形
- **拼图**：1–9 张照片拼 1×2 到 3×3 六种网格，单元圆角 0–50%、单元描边 0–16 px 与边框色；**双重曝光**：菜单一键选第二张图，滤色 55% 叠加
- **画布与尺寸**：16–8000 px 自定义分辨率、背景色、构图网格（三分 / 黄金分割 / 中心十字）、适应窗口、轻点收起操作栏、整幅重采样、自动裁掉透明边；新建画布自带设备尺寸模板（手表 240×320 / 手机壁纸 / 4:5 / 方形 / A4 / 2K）
- **界面边距**：50%–250% 可调，四档预设，本地记忆
- **导出**：JPG / PNG / WEBP / BMP / TIFF / GIF，可调质量、长边、画框（直角 / 圆角 / 双线 / 胶片）、水印
- **其他**：20 步撤销重做与历史面板、检查更新、照片信息（EXIF）

## 3.26 新增

- 形状外描边：填充与空心形状都能加边，宽度与颜色可调
- 拼图圆角 + 单元描边：`clipPath` 圆角裁切后描边，四角露出底色
- RGB 调色「最近使用」12 色，SharedPreferences 持久化，点色块回填滑杆
- 构图网格四模式：关闭 / 三分线 / 黄金分割 / 中心十字

## 重点功能用法

- 形状描边：菜单「添加形状」→ 形状 / 颜色 → 外描边宽度滑杆 + 描边色芯片。
- 拼图圆角：菜单「拼图（多图）」→ 圆角 0–50%、描边 0–16 px、边框色。
- 最近颜色：任意「RGB」入口，点最近色块直接填入 R/G/B。
- 选区布尔：选区面板「加选 / 减选 / 交集」，先保留当前选区再拖新形状，按 `Path.op` 精确合并。
- 锁定透明像素：图层属性开启后画笔只改已有像素，适合给贴纸 / 抠图上色。
- 提取配色：调整面板「提取配色」，按面积取 8 个主色，点色块设为画笔与文字颜色。
- 双重曝光：菜单 →「双重曝光」，选第二张图自动建滤色 55% 图层。
- 裁掉透明边：菜单 →「裁掉透明边」，按合成 alpha 找边界自动裁四周空白。

## 体积优化

3.24 从 160,582 B 压到 135,456 B（−15.6%），3.25 新增代码回到 139,552 B，3.26 在同等体积下加入四项功能：

1. `javac -g:none` + R8 `--release` shrink / obfuscate（`-repackageclasses`），保留 `-keep class MainActivity { *; }`：收紧到只 keep 构造器会误删 688 个方法。
2. `classes.dex` 用 zopfli 重压缩：`recomp.py` 自写 zip 布局并写原生 deflate 流。
3. 签名只保留 v2 / v3（`--v1-signing-enabled false`）；minSdk 24 起系统支持 v2。
4. 启动图标只留一份 192 px WebP。

`NO_SHRINK=1 bash build.sh` 可回退到不压缩构建。

## 格式支持

输入 12 种：JPG、PNG、WEBP、GIF（动图）、BMP、HEIC、HEIF、AVIF、ICO、TGA、TIFF、PSD、PPM（后七类为自研解码）。输出 6 种（详见 [docs/FORMATS.md](docs/FORMATS.md)）。

## 检查更新

读本仓 `update.json`（Contents API，失败回退 raw），比对 `versionCode` 后展示版本与更新内容，经 DownloadManager 下载并拉起安装。

## 构建

```bash
export JAVA_HOME=/path/to/jdk17
export ANDROID_HOME=/path/to/android-sdk
bash build.sh                 # R8 + zopfli 压缩构建
NO_SHRINK=1 bash build.sh     # 不压缩，便于排查
```

JDK 17 + platform 34 + build-tools 34.0.0 + cmdline-tools 里的 r8.jar，流程见 [docs/BUILD.md](docs/BUILD.md)。

## 目录

```
app/src/main/AndroidManifest.xml
app/src/main/java/com/lightforge/photo/
  MainActivity.java   界面、面板、菜单、导出、更新、RGB 调色 + 最近颜色、富文本、边距、图层属性、选区、抠图、白平衡、透视、拼图（圆角 / 描边）、双曝光、配色提取、EXIF、直方图、重采样、透明边裁切、构图网格
  CanvasView.java     合成预览与触摸、画笔（13 种）、裁剪、选区框 / 套索 / 多边形 / 布尔合并、透视角点、取色、辅助线（三分 / 黄金 / 中心）
  Doc.java             文档模型、图层栈、历史快照、渲染、裁剪画布、合并所有、整幅重采样
  Layer.java           图层、17 种混合模式、蒙版、图层样式、锁定透明像素、文字 / 富文本、15 种形状（含外描边）、动图规格
  Adjust.java          非破坏性调整参数、LUT / 颜色矩阵、渐变 ND、镜头光晕
  ImageProc.java       像素管线（模糊、镜像、去雾、降噪、风格化、星芒、浮雕、油画、二值化、渐变映射、HDR、LUT）
  Presets.java / ImageCodec.java / GifCodec.java / UpdateChecker.java / Exporter.java
  Ui.java / MiniSlider.java / IconView.java / CurveView.java
app/src/main/res/      图标（单档 192 px WebP）与主题
build.sh / recomp.py / proguard.txt / docs / update.json
```

## 说明

第三方个人作品，与任何商业软件无关联。手表设备建议 Android 8.0 以上（minSdk 24）。
