# 光影工坊 LightForge

安卓单 Activity 的图层化照片编辑器，纯本地运行：无 Gradle、无 AndroidX、无第三方库、不申请网络权限。

- 当前版本：**3.5**（versionCode 8）
- 包名：`com.lightforge.photo`，minSdk 24 / targetSdk 34
- 安装包体积：229 KB

## 下载

| 内容 | 大小 | 下载 |
| --- | --- | --- |
| APK（v3.5） | 234,305 B | https://aka.doubaocdn.com/s/IbWPah0drc |
| 源码包（v3.5） | 202,551 B | https://aka.doubaocdn.com/s/hdhGlHnEUs |

SHA256 校验：

```
APK     4008e2545ce8a02a2671d2cfcd3e620c4aa0d3655e945d8af1b8e8cdb2bf3a85
源码包  9c88499c5d83f8ad88983fe126abf7f42cfba3932938ce0945aab7abf5492d08
```

> GitHub 连接器只能写入文本文件，APK 与源码压缩包暂以直链形式提供；解压源码包后即可用 `bash build.sh` 全量重建。

## 功能概览

**图层**

- 10 种混合模式、上下移动、复制、向下合并、删除、显隐、不透明度
- 图层样式：投影、描边、外发光
- 渐变填充层、纯色填充层、图层蒙版（画笔隐藏/恢复）、形状蒙版（圆/圆角/心形/星形/椭圆）

**调整（Camera Raw 式，非破坏性）**

- 曝光、亮度、对比度、高光、阴影、饱和度、自然饱和度、色相、色温、色调、褪色、锐化、模糊、暗角、颗粒
- 曲线（主/R/G/B 四通道 + 直方图 + 可拖节点）、色阶
- 分色 HSL（8 色域 × 3）、色彩平衡（阴影/中间调/高光）、分离色调、黑白混合
- 清晰度、人像磨皮、美白、红润、去雾、降噪、星芒、镜像（水平/垂直/四象限）
- 风格化：素描、卡通、版画；局部色彩（只保留指定色相）
- 自动色调、自动白平衡；调整参数复制/粘贴

**特效**：动感模糊（带角度）、径向模糊、移轴、光晕、漏光、色差、色调分离、像素化、反相  
**滤镜**：44 组预设 + 强度调节  
**文字**：字号、字距、行距、描边、粗细/斜体/衬线、阴影、底板、对齐、色板  
**贴纸 / 形状**：18 款表情贴纸、12 种矢量形状  
**画笔**：软硬笔、方头笔、大小、透明度、硬度、橡皮、取色器，特效笔刷含马赛克、局部模糊、仿制图章、减淡、加深、红眼修复、锐化  
**变换**：裁剪（比例锁 + 四角拖动）、90° 旋转、翻转、自由变换、元素大小精确设置、拉直旋转  
**画布**：任意分辨率 16–8000 px、8 种快填比例、背景色（透明/白/黑/色板任意色）、9 宫格锚点改尺寸  
**其它**：20 步历史记录面板可跳转、长按对比原图、构图网格、导出画框与自定义水印

**格式**

- 可打开：JPG、PNG、WEBP、GIF（多帧动图自动播放）、BMP、HEIC/HEIF、AVIF、ICO、TGA、TIFF、PSD、PPM/PGM
- 可导出：JPG、PNG、WEBP、BMP、TIFF、GIF（存在动图图层时导出动画 GIF）

## 构建

需要 JDK 17 与 Android SDK（`platforms;android-34` + `build-tools;34.0.0`）。

```bash
bash build.sh
```

脚本按 aapt2 → javac → d8 → zipalign → apksigner 的顺序手工打包，产物为仓库根目录的 `LightForge.apk`。签名密钥 `keystore.jks` 不入库，缺失时代码会自动生成。

## 目录结构

```
app/src/main/AndroidManifest.xml
app/src/main/res/                    图标与主题
app/src/main/java/com/lightforge/photo/
  MainActivity.java   全部 UI 与面板
  CanvasView.java     画布绘制/触摸/工具
  Doc.java            文档、图层栈、历史快照
  Layer.java          图层、混合模式、样式、文字/形状、蒙版
  Adjust.java         调整参数与 LUT
  ImageProc.java      像素处理管线
  CurveView.java      曲线编辑控件
  Presets.java        44 组预设
  IconView.java       矢量图标绘制
  Ui.java             主题与控件工厂
  MiniSlider.java     滑杆控件
  Exporter.java       导出到相册/分享
  ImageCodec.java     12 种格式解码与 BMP/TIFF 编码
  GifCodec.java       GIF 多帧解码与动画编码
build.sh
```

## 说明

- 所有处理都在设备本地完成，不上传任何图片
- 未做真机 / 模拟器测试，只做构建期校验（`aapt2 dump badging`、`apksigner verify`）
