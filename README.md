# 光影工坊 LightForge

安卓图层化照片编辑器，功能对标 Photoshop 的核心工作流。纯 Java 手写，无 Gradle、无 AndroidX、无任何第三方库，单 Activity 全代码构建 UI。

支持手机与安卓手表（240×320 小屏专项适配），界面边距可调。所有图片处理均在设备本地完成，不上传任何图片。

**安装包 141 KB**（R8 压缩 + WebP 图标，功能未做任何删除）。

## 下载

| 版本 | 安装包 | 体积 | SHA256 |
| --- | --- | --- | --- |
| 3.15 | [下载](https://aka.doubaocdn.com/s/QULltEBbk3) | 144,198 B | `62021eaa5fef97c71e334b3c37498c10fafcfc6161db74c6bdb2be497abb58ee` |
| 3.14 | [下载](https://aka.doubaocdn.com/s/Ij2q6v23FU) | 140,102 B | `abd18d32cdca266e1d3fccf5fbdfc076eb5d13a2588a2d0514c6d5501706f800` |
| 3.13 | [下载](https://aka.doubaocdn.com/s/Cv5WpV3t9U) | 136,006 B | `84cc11f138d9f3cf7e7e3456377db12ceb52cef0d687e00552ed94b75de49339` |

源包直链：https://aka.doubaocdn.com/s/hdhGlHnEUs

> GitHub 只能存文本，安装包以直链形式提供；`update.json` 为应用内检查更新读取的版本清单。

## 功能

- **图层**：多图层、10 种混合模式、不透明度、锁定、对齐到画布六向、蒙版、渐变蒙版、按色抠图蒙版、图层样式（投影 / 描边 / 外发光）、复制、上下移动、向下合并、合并所有、新建空白图层、渐变与纯色填充层
- **抠图**：图层面板 →「抠图」，画布点取颜色后按容差生成蒙版，去背景或只留同色，可清除
- **选区**（第 13 个工具）：矩形 / 椭圆拖选，虚线框 + 外区压暗；羽化 0–60 px；全选 / 反选 / 取消；填充（取当前色）、清除内容、裁剪画布到选区、复制为新层
- **调整**：15 项基础调整 + 曲线（RGB 四通道 + 直方图）、色阶、分色 HSL、色彩平衡、分离色调、黑白混合、清晰度、HDR 细节、人像磨皮、美白红润、白平衡吸管
- **特效**：动感 / 径向 / 移轴模糊、光晕、漏光、色差、色调分离、像素化、反相、星芒、浮雕、油画、二值化、双色渐变映射、镜像、去雾、降噪、素描 / 卡通 / 版画、局部色彩、自动色调 / 白平衡、拉直旋转、形状蒙版
- **预设**：44 组，可调强度
- **画笔**：软硬笔 / 方头笔、橡皮、马赛克、局部模糊、仿制图章、减淡、加深、红眼修复、锐化，可调大小、透明度、硬度
- **文字**：整体样式 + 富文本（按字符区间设粗 / 斜 / 衬线 / 下划线、颜色、字号倍率）
- **图形**：12 种矢量形状、表情贴纸；**颜色**：全处 RGB 数值精调 + 22 色板
- **变换与裁剪**：裁剪比例锁、旋转、翻转、自由变换、非等比拉伸、元素大小
- **画布与尺寸**：16–8000 px 自定义分辨率、背景色、构图网格、适应窗口、轻点收起操作栏、整幅图像重采样
- **界面边距**：50%–250% 可调，只改留白不改控件尺寸，紧凑 / 标准 / 宽松 / 极宽预设，记忆在本地
- **导出**：JPG / PNG / WEBP / BMP / TIFF / GIF，可调质量、长边、画框、水印；GIF 保留动画
- **其他**：20 步撤销重做与历史面板、检查更新

## 抠图与白平衡用法

- 抠图：图层面板快捷栏「抠图」→「取色」→ 在画布点背景色 → 选「去背景」或「只留同色」→ 调容差（0–100%）→「应用蒙版」。蒙版只是隐藏像素，随时可清除。
- 白平衡吸管：调整面板点「白平衡吸管」，在画布上点一处应为中性灰的位置，程序按色温 / 色调通道模型反解补偿值并写回滑杆。
- HDR 细节：大半径局部对比，拉高纹理同时提亮暗部，人像可先磨皮再上 HDR 避免噪点。

## 选区用法

工具栏「选区」→ 在画布上拖出矩形或椭圆。面板里：

- 羽化：0–60 px，填充 / 清除时边缘做软过渡
- 全选 / 反选 / 取消
- 填充：把当前色刷进选区，作用于当前图层（会先烘焙该层变换）
- 清除内容：选区内的像素变透明
- 裁剪画布到选区：按选区外接矩形裁掉画布（图层坐标平移，非破坏）
- 复制为新层：把选区内容拆成独立图层

锁定的图层不能画笔、裁剪或做选区操作，需先在图层列表点锁头解锁。

## 体积优化

`javac -g:none` + R8 shrink / obfuscate（`proguard.txt`，`-repackageclasses`）+ dex 最高压缩 + 图标签 WebP；`NO_SHRINK=1 bash build.sh` 可回退到不压缩构建。

## 界面边距与图像尺寸

菜单 →「界面边距」：50%–250% 滑杆 + 四档预设，应用后界面重建而文档与历史保留（`Ui.MARGIN`）。
菜单 →「图像尺寸」：填宽高重采样，图层位图、蒙版、坐标、文字字号、形状同步缩放，单边上限 6000 px。

## 格式支持

输入 12 种：JPG、PNG、WEBP、GIF（动图）、BMP、HEIC、HEIF、AVIF、ICO、TGA、TIFF、PSD、PPM（后七类为自研解码）。输出 6 种（详见 [docs/FORMATS.md](docs/FORMATS.md)）。

## 检查更新

读本仓 `update.json`（Contents API，失败回退 raw），比对 `versionCode` 后展示版本与更新内容，经 DownloadManager 下载并拉起安装；未授权时跳系统设置。

## 构建

```bash
export JAVA_HOME=/path/to/jdk17
export ANDROID_HOME=/path/to/android-sdk
bash build.sh                 # R8 压缩构建
NO_SHRINK=1 bash build.sh     # 不压缩，便于排查
```

JDK 17 + platform 34 + build-tools 34.0.0 + cmdline-tools 里的 r8.jar，流程见 [docs/BUILD.md](docs/BUILD.md)。

## 目录

```
app/src/main/AndroidManifest.xml
app/src/main/java/com/lightforge/photo/
  MainActivity.java   界面、面板、菜单、导出、更新、RGB 调色、富文本、界面边距、图层属性、选区、抠图、白平衡、重采样
  CanvasView.java     合成预览与触摸、画笔、裁剪、选区框、通用取色、适应窗口、轻点收起操作栏
  Doc.java            文档模型、图层栈、历史快照、渲染、裁剪画布、合并所有、整幅重采样
  Layer.java          图层、混合模式、蒙版、图层样式、文字 / 富文本、形状、动图规格
  Adjust.java         非破坏性调整参数、LUT / 颜色矩阵、新特效字段
  ImageProc.java      像素管线（模糊、镜像、去雾、降噪、风格化、星芒、浮雕、油画、二值化、渐变映射、HDR）
  Presets.java / ImageCodec.java / GifCodec.java / UpdateChecker.java / Exporter.java
  Ui.java / MiniSlider.java / IconView.java / CurveView.java
app/src/main/res/     图标（WebP）与主题
build.sh / proguard.txt / docs / update.json
```

## 说明

第三方个人作品，与任何商业软件无关联。手表设备建议 Android 8.0 以上（minSdk 24）。
