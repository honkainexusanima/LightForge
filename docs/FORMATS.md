# 格式支持

## 输入（12 种）

| 格式 | 解码方式 | 备注 |
| --- | --- | --- |
| JPG / JPEG | 系统 BitmapFactory / ImageDecoder | 自动按 EXIF 方向矫正 |
| PNG | 系统 | 支持透明通道 |
| WEBP | 系统 | 静态图取首帧 |
| GIF | 自研 GifCodec | 解出全部帧，画布循环播放，支持处置方式 0/1/2/3 与隔行扫描 |
| BMP | 自研 | 1/4/8/16/24/32 位，含调色板，支持顶置/底置 DIB |
| HEIC / HEIF | ImageDecoder（API 28+） | 老系统回退 BitmapFactory |
| AVIF | ImageDecoder（Android 12+） | 同上 |
| ICO | 自研 | 自动选最大尺寸，兼容 PNG 型与 DIB 型 |
| TGA | 自研 | 真彩/调色板/灰度，支持 RLE 与上下左右原点 |
| TIFF | 自研 | 未压缩、LZW（EarlyChange）、Deflate、PackBits，多 strip |
| PSD | 自研 | 读取合成图，原始与 RLE 压缩、RGB/灰度、8/16 位 |
| PPM / PGM | 自研 | P2/P3/P5/P6 |

解码入口按文件头魔数判别，不依赖扩展名；`ACTION_OPEN_DOCUMENT` 使用 `*/*` + 常见 image MIME，因此 PSD、TGA 这类无标准 MIME 的文件也能选中。

## 输出（6 种）

| 格式 | 编码 | 说明 |
| --- | --- | --- |
| JPG | Bitmap.compress | 质量 40–100 |
| PNG | Bitmap.compress | 支持透明 / 画布色 |
| WEBP | Bitmap.compress | API 30+ 走 WEBP_LOSSY |
| BMP | 自研 24 位写出 | 兼容 Windows 查看器 |
| TIFF | 自研基线 TIFF | 单 strip、未压缩 RGB |
| GIF | 自研 | 单帧静态图；画布存在动图图层时导出动画 GIF（每帧局部调色板 + 固定 9 位 LZW，满 512 码发 clear 重置） |

## 内存保护

- 静态图长边上限 2560 px 解码
- GIF 动图长边上限 1600 px，总像素超 3200 万自动停止加帧，最多 120 帧
- 导出动画 GIF 时重采样至长边 1080 px，最多取 40 帧
