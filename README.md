# 光影工坊 LightForge

安卓图层化照片编辑器，功能对标 Photoshop 的核心工作流。纯 Java 手写，无 Gradle、无 AndroidX、无任何第三方库，单 Activity 全代码构建 UI。

支持手机与安卓手表（240×320 小屏专项适配），界面边距可调。所有图片处理均在设备本地完成，不上传任何图片。

**安装包 149 KB**（R8 压缩 + WebP 图标，功能未做任何删除）。

## 下载

| 版本 | 安装包 | 体积 | SHA256 |
| --- | --- | --- | --- |
| 3.18 | [下载](https://aka.doubaocdn.com/s/FZJvdrXw48) | 152,390 B | `eafd5d9bd4669e10e33799591ea6fb0bb33f84b6495c0e3e3f3a6f4848ab8a87` |
| 3.17 | [下载](https://aka.doubaocdn.com/s/VwRar8jv8j) | 148,294 B | `6bffe1825e4087dcec98dff0d2638f12eb1b3968f77740535fc733561a9c775c` |
| 3.16 | [下载](https://aka.doubaocdn.com/s/ra53FuXhqS) | 148,294 B | `5ec2774a5e8a1d74ea5b90aa58ff2bd9f99f91525a76ac8f00692db909269c02` |

源包直链：https://aka.doubaocdn.com/s/hdhGlHnEUs

> GitHub 只能存文本，安装包以直链形式提供；`update.json` 为应用内检查更新读取的版本清单。

## 功能

- **图层**：多图层、10 种混合模式、不透明度、锁定、对齐到画布六向、蒙版、渐变蒙版、按色抠图蒙版、图层样式（投影 / 描边 / 外发光）、复制、上下移动、向下合并、合并所有、新建空白图层、渐变与纯色填充层
- **抠图**：图层面板 →「抠图」，画布点取颜色后按容差生成蒙版，去背景或只留同色
- **选区**（第 13 个工具）：矩形 / 椭圆 / 套索；虚线框 + 外区压暗；羽化 0–60 px；全选 / 反选 / 取消；填充、清除、裁剪画布、复制为新层
- **调整**：15 项基础调整（含阴影 / 高光 / 色温 / 色调）+ 曲线、色阶、分色 HSL、色彩平衡、分离色调、黑白混合、清晰度、HDR 细节、磨皮、美白、白平衡吸管
- **特效**：动感 / 径向 / 移轴模糊、光晕、漏光、色差、色调分离、像素化、反相、星芒、浮雕、油画、二值化、双色渐变映射、镜像、去雾、降噪、素描 / 卡通 / 版画、局部色彩、自动色调、拉直旋转、六组电影 LUT
- **预设**：44 组，可调强度
- **画笔**（11 种）：普通、马赛克、局部模糊、仿制图章、减淡、加深、红眼修复、锐化、涂抹、局部换色、**液化**；可调大小、透明度、硬度
- **文字**：整体样式 + 富文本（区间粗 / 斜 / 衬线 / 下划线、颜色、字号倍率），字距 / 行距 / 对齐 / 底板 / **竖排**
- **图形**：15 种矢量形状（含对话气泡、云朵、闪电）、表情贴纸；**颜色**：全处 RGB 精调 + 22 色板
- **变换与裁剪**：裁剪比例锁、旋转、翻转、自由变换、非等比拉伸、精确尺寸、四点透视变形
- **拼图**：1–9 张照片拼 1×2 到 3×3 六种网格，间距与底色可调
- **画布与尺寸**：16–8000 px 自定义分辨率、背景色、构图网格、适应窗口、轻点收起操作栏、整幅重采样
- **界面边距**：50%–250% 可调，四档预设，本地记忆
- **导出**：JPG / PNG / WEBP / BMP / TIFF / GIF，可调质量、长边、画框、水印；GIF 保留动画
- **其他**：20 步撤销重做与历史面板、检查更新

## 重点功能用法

- 液化：画笔面板选「液化」，按住往外拖即可把笔刷内的像素推着走，适合微调脸型与拉长物体；切换笔刷会自动清缓存。
- 竖排：文字面板点「竖排（字直立，自上而下）」，多行自动从右往左排成列，适合中文标题与竖排海报。
- 电影 LUT：特效面板六选一（青橙 / 漂白 / 暖复古 / 冷 Noir / 褪色 / 赛博）。
- 涂抹 / 局部换色：画笔面板对应选项，涂抹像油画一样拖尾，换色只改色相、保留明度与饱和。
- 套索 / 透视 / 拼图 / 抠图 / 白平衡吸管：见上一版说明，入口未变。

## 选区用法

工具栏「选区」→ 拖出矩形 / 椭圆，或选套索自由圈选。面板：全选、反选、取消、羽化 0–60 px、填充、清除内容、裁剪画布到选区、复制为新层。

锁定的图层不能画笔、裁剪或做选区操作，需先在图层列表点锁头解锁。

## 体积优化

`javac -g:none` + R8 shrink / obfuscate（`proguard.txt`，`-repackageclasses`）+ dex 最高压缩 + 图标签 WebP；`NO_SHRINK=1 bash build.sh` 可回退到不压缩构建。

## 界面边距与图像尺寸

菜单 →「界面边距」：50%–250% 滑杆 + 四档预设，应用后界面重建而文档与历史保留。
菜单 →「图像尺寸」：填宽高重采样，图层位图、蒙版、坐标、文字字号、形状同步缩放，单边上限 6000 px。

## 格式支持

输入 12 种：JPG、PNG、WEBP、GIF（动图）、BMP、HEIC、HEIF、AVIF、ICO、TGA、TIFF、PSD、PPM（后七类为自研解码）。输出 6 种（详见 [docs/FORMATS.md](docs/FORMATS.md)）。

## 检查更新

读本仓 `update.json`（Contents API，失败回退 raw），比对 `versionCode` 后展示版本与更新内容，经 DownloadManager 下载并拉起安装。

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
  MainActivity.java   界面、面板、菜单、导出、更新、RGB 调色、富文本、界面边距、图层属性、选区、抠图、白平衡、透视、拼图、重采样
  CanvasView.java     合成预览与触摸、画笔（含涂抹 / 换色 / 液化）、裁剪、选区框 / 套索、透视角点、通用取色、适应窗口
  Doc.java            文档模型、图层栈、历史快照、渲染、裁剪画布、合并所有、整幅重采样
  Layer.java          图层、混合模式、蒙版、图层样式、文字 / 富文本（含竖排）、15 种形状、动图规格
  Adjust.java         非破坏性调整参数、LUT / 颜色矩阵、特效字段
  ImageProc.java      像素管线（模糊、镜像、去雾、降噪、风格化、星芒、浮雕、油画、二值化、渐变映射、HDR、LUT）
  Presets.java / ImageCodec.java / GifCodec.java / UpdateChecker.java / Exporter.java
  Ui.java / MiniSlider.java / IconView.java / CurveView.java
app/src/main/res/     图标（WebP）与主题
build.sh / proguard.txt / docs / update.json
```

## 说明

第三方个人作品，与任何商业软件无关联。手表设备建议 Android 8.0 以上（minSdk 24）。
