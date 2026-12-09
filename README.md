# 光影工坊 LightForge

安卓图层化照片编辑器，功能对标 Photoshop 核心工作流。纯 Java 手写，无 Gradle、无 AndroidX、无第三方库，单 Activity 全代码 UI。支持手机与安卓手表（240×320 专项适配），界面边距可调，所有处理本地完成。

**安装包 140 KB**（R8 + zopfli + WebP 单档图标）。

## 下载

| 版本 | 安装包 | 体积 | SHA256 |
| --- | --- | --- | --- |
| 3.28 | [下载](https://aka.doubaocdn.com/s/RWZnJKALAA) | 143,648 B | `00f559ba76d5104f82067488dfb9485797353f3f594ab7b983eea0edf4d2492c` |
| 3.27 | [下载](https://aka.doubaocdn.com/s/0eUMq8WUTi) | 143,648 B | `7ea893481020912c5e4c6b4012b7b156225cade2d90b8e7ddbfc19bb57284959` |
| 3.26 | [下载](https://aka.doubaocdn.com/s/G6TmHl5cSx) | 139,552 B | `0eee8bf042b76a5f9edc26dff6c498371a4f2cc17dba77836e2df0cd8a6eefbd` |
| 3.25 | [下载](https://aka.doubaocdn.com/s/JKyEDgVngg) | 139,552 B | `153b5592cb2569c12856c385848fc200e4d5c43b3ce0e53c194b60d80676ae96` |
| 3.24 | [下载](https://aka.doubaocdn.com/s/DuXkj80XjK) | 135,456 B | `1f20e15659f399c3c07de2993829c833affaf76954d6fe2974976771f268bfb3` |

源包直链：https://aka.doubaocdn.com/s/hdhGlHnEUs

> 安装包以直链提供，`update.json` 供应用内检查更新。

## 功能

- **图层**：17 种混合模式、不透明度、锁定 / 锁定透明像素、六向对齐、蒙版 / 渐变蒙版 / 按色抠图 / 选区转蒙版、图层样式、复制、合并、空白层 / 填充层；快捷条含反相、黑白、水平 / 垂直镜像
- **选区**：矩形 / 椭圆 / 套索 / 多边形，加选 / 减选 / 交集布尔，羽化、填充、清除、裁剪、复制为新层、沿边描边、转蒙版
- **调整**：15 项 + 曲线、色阶、分色 HSL、色彩平衡、分离色调、黑白混合、清晰度、HDR、磨皮、美白、白平衡吸管、直方图、提取配色；可一键「应用到全部」图层
- **特效**：动感 / 径向 / 移轴模糊、光晕、漏光、色差、色调分离、像素化、反相、星芒、浮雕、油画、二值化、渐变映射、镜像、去雾、降噪、素描 / 卡通 / 版画、局部色彩、渐变 ND、镜头光晕、六组 LUT
- **预设 44 组**；**画笔 13 种**；**文字**富文本 + 5 字体族 + 竖排 / 霓虹；**图形 15 种**，支持渐变填充（线性 / 径向）与实线 / 虚线描边
- **拼图**：1–9 张，六种网格，单元圆角与描边；双击��；**双重曝光**
- **画布**：16–8000 px、背景色、构图网格（三分线数 2–12 / 黄金 / 中心）、适应窗口、轻点收起栏、重采样、自动裁透明边、设备尺寸模板
- **导出**：JPG / PNG / WEBP / BMP / TIFF / GIF，质量 / 长边 / 四种画框 / 水印（内容 + 九宫格位置）；批量导出三尺寸
- **其他**：20 步撤销、检查更新、EXIF、界面边距 50%–250%

详细历史见 [docs/CHANGELOG.md](docs/CHANGELOG.md)，格式见 [docs/FORMATS.md](docs/FORMATS.md)，构建见 [docs/BUILD.md](docs/BUILD.md)。

## 体积优化

`javac -g:none` + R8 shrink/obfuscate（保留 `-keep class MainActivity { *; }`）、dex zopfli 重压缩（`recomp.py`）、仅 v2/v3 签名、单档 192 px WebP 图标。`NO_SHRINK=1 bash build.sh` 可回退不压缩。

## 检查更新

读 `update.json`（Contents API，失败回退 raw），比对 `versionCode` 后展示内容并经 DownloadManager 安装。

## 构建

```bash
export JAVA_HOME=/path/to/jdk17
export ANDROID_HOME=/path/to/android-sdk
bash build.sh
```

JDK 17 + platform 34 + build-tools 34.0.0 + r8.jar。

## 说明

第三方个人作品，与商业软件无关联。手表建议 Android 8.0+（minSdk 24）。
