# 光影工坊 LightForge

安卓图层化照片编辑器，功能对标 Photoshop 的核心工作流。纯 Java 手写，无 Gradle、无 AndroidX、无任何第三方库，单 Activity 全代码构建 UI。

支持手机与安卓手表（240×320 小屏专项适配），界面边距可调。所有图片处理均在设备本地完成，不上传任何图片。

**安装包 140 KB**（R8 + zopfli + WebP 单档图标，功能未做任何删除）。

## 下载

| 版本 | 安装包 | 体积 | SHA256 |
| --- | --- | --- | --- |
| 3.27 | [下载](https://aka.doubaocdn.com/s/0eUMq8WUTi) | 143,648 B | `7ea893481020912c5e4c6b4012b7b156225cade2d90b8e7ddbfc19bb57284959` |
| 3.26 | [下载](https://aka.doubaocdn.com/s/G6TmHl5cSx) | 139,552 B | `0eee8bf042b76a5f9edc26dff6c498371a4f2cc17dba77836e2df0cd8a6eefbd` |
| 3.25 | [下载](https://aka.doubaocdn.com/s/JKyEDgVngg) | 139,552 B | `153b5592cb2569c12856c385848fc200e4d5c43b3ce0e53c194b60d80676ae96` |
| 3.24 | [下载](https://aka.doubaocdn.com/s/DuXkj80XjK) | 135,456 B | `1f20e15659f399c3c07de2993829c833affaf76954d6fe2974976771f268bfb3` |
| 3.23 | [下载](https://aka.doubaocdn.com/s/CGmxSVpvHs) | 160,582 B | `3f86fa39a3071135c97f4a2bb7cb9755e39430ca1777e27512d7fd3d541c05a8` |

源包直链：https://aka.doubaocdn.com/s/hdhGlHnEUs

> GitHub 只能存文本，安装包以直链形式提供；`update.json` 为应用内检查更新读取的版本清单。

## 功能

- **图层**：多图层、17 种混合模式、不透明度、锁定、锁定透明像素、六向对齐、蒙版、渐变蒙版、按色抠图、选区转蒙版、图层样式（投影 / 描边 / 外发光，可拷样式 / 贴样式）、复制、上下移动、向下合并、合并所有、空白层、填充层；快捷条含「反相」「黑白」一键处理
- **选区**（第 13 个工具）：矩形 / 椭圆 / 套索 / 多边形；加选 / 减选 / 交集布尔运算；羽化 0–60 px；填充、清除、裁剪画布、复制为新层、沿选区描边、转为蒙版
- **调整**：15 项基础 + 曲线、色阶、分色 HSL、色彩平衡、分离色调、黑白混合、清晰度、HDR 细节、磨皮、美白、白平衡吸管、直方图、提取配色
- **特效**：动感 / 径向 / 移轴模糊、光晕、漏光、色差、色调分离、像素化、反相、星芒、浮雕、油画、二值化、双色渐变映射、镜像、去雾、降噪、素描 / 卡通 / 版画、局部色彩、自动色调、渐变 ND、镜头光晕、拉直旋转、六组电影 LUT
- **预设**：44 组可调强度；**画笔**（13 种）：普通、马赛克、局部模糊、仿制图章、减淡、加深、红眼修复、锐化、涂抹、局部换色、液化、污点修复、喷枪
- **文字**：整体样式 + 富文本（区间粗 / 斜 / 衬线 / 下划线、颜色、字号倍率），字体族 5 种，字距 / 行距 / 对齐 / 底板 / 描边色 / 竖排 / 霓虹发光
- **图形**：15 种矢量形状，支持 0–48 px 外描边（五色）与线性 / 径向渐变填充（角度可调）、表情贴纸；**颜色**：全处 RGB 精调 + 22 色板 + 最近使用 12 色
- **变换与裁剪**：裁剪比例锁、旋转、翻转、自由变换、非等比拉伸、精确尺寸、四点透视变形
- **拼图**：1–9 张照片拼 1×2 到 3×3，单元圆角 0–50%、单元描边 0–16 px；**双重曝光**：滤色 55% 叠加
- **画布**：16–8000 px 自定义分辨率、背景色、构图网格（三分 / 黄金 / 中心）、适应窗口、轻点收起操作栏、整幅重采样、自动裁透明边；新建自带设备尺寸模板
- **导出**：JPG / PNG / WEBP / BMP / TIFF / GIF，质量 / 长边 / 四种画框 / 水印（内容 + 九宫格位置）；菜单「批量导出」一次出原图 / 2048 / 1080
- **其他**：20 步撤销重做、检查更新、照片信息（EXIF）、界面边距 50%–250%

## 3.27 新增

- 形状渐变填充：线性 / 径向，第二色可调，角度 0–360°，与主色、外描边共存
- 水印九宫格位置：九个基点任选，不再固定左下角
- 批量导出：一次输出原图 / 长边 2048 / 长边 1080 三份 JPG
- 图层面板快捷「反相」「黑白」，可撤销
- 菜单补齐「双重曝光」「照片信息」入口

## 重点功能用法

- 形状渐变：菜单「添加形状」→ 渐变填充（无 / 线性 / 径向）+ 第二色 + 角度。
- 批量导出：菜单 →「批量导出」→ 三份尺寸自动进相册。
- 水印位置：导出面板「水印位置」三行九宫格芯片。
- 形状描边：外描边宽度 0–48 px + 白 / 黑 / 金 / 红 / RGB。
- 拼图圆角：菜单「拼图（多图）」→ 圆角 0–50%、描边 0–16 px。
- 选区布尔：选区面板「加选 / 减选 / 交集」，按 `Path.op` 精确合并。
- 锁定透明像素：图层属性开启后画笔只改已有像素。
- 裁掉透明边：菜单 →「裁掉透明边」，按合成 alpha 自动裁四周空白。

## 体积优化

3.24 从 160,582 B 压到 135,456 B（−15.6%），3.25 回到 139,552 B，3.26 持平，3.27 四项功能后 143,648 B：

1. `javac -g:none` + R8 `--release` shrink / obfuscate（`-repackageclasses`），保留 `-keep class MainActivity { *; }`。
2. `classes.dex` 用 zopfli 重压缩（`recomp.py` 自写 zip 布局 + 原生 deflate 流）。
3. 签名只留 v2 / v3；启动图标单档 192 px WebP。

`NO_SHRINK=1 bash build.sh` 可回退不压缩构建。

## 格式支持

输入 12 种：JPG、PNG、WEBP、GIF（动图）、BMP、HEIC、HEIF、AVIF、ICO、TGA、TIFF、PSD、PPM（后七类自研解码）。输出 6 种（详见 [docs/FORMATS.md](docs/FORMATS.md)）。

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
app/src/main/java/com/lightforge/photo/
  MainActivity.java   界面、面板、菜单、导出（批量 / 水印九宫格）、更新、RGB 调色 + 最近颜色、富文本、边距、图层属性与快捷反相 / 黑白、选区、抠图、白平衡、透视、拼图、双曝光、EXIF、直方图
  CanvasView.java     合成预览与触摸、画笔 13 种、裁剪、选区布尔、透视、取色、辅助线四种
  Doc.java / Layer.java / Adjust.java / ImageProc.java / Presets.java
  ImageCodec.java / GifCodec.java / UpdateChecker.java / Exporter.java
  Ui.java / MiniSlider.java / IconView.java / CurveView.java
build.sh / recomp.py / proguard.txt / docs / update.json
```

## 说明

第三方个人作品，与任何商业软件无关联。手表设备建议 Android 8.0 以上（minSdk 24）。
