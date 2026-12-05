# PanoMotion Studio v1.1

全景运镜工作室：本地全景照片导入、关键帧轨迹、运镜模板、MP4视频导出。

- 自动识别约2:1等距柱状全景，读取 JPEG EXIF 相机信息及前4 MiB中的标准 XMP GPano 裁切参数。
- 支持 GPano 自动补齐、手动裁切、缺天空、压缩全景、小行星立体反投影；未知方图需手动选格式。缺失区域以中性灰或边缘延展填充，不生成真实景物。
- 120fps 仅使用 WebCodecs 逐帧 H.264 MP4，要求设备支持尺寸和编码级别，不自动退回实时录制。验证帧数、时间戳、容器时间基准。实际设备支持待测试。
- v1 工程仍可打开，非标准原图需确认投影；v2 保存输入格式设置。
- 小行星假设天底居中，手动设定圆边缘角度，反投影纹理最长边4096。标准纹理最长边8192且受GPU限制。

Cloudflare Workers 静态资源部署：`npx wrangler deploy`，资源目录 `public/`。

Production: https://panomotion-studio.sjtusong-0aa.workers.dev/
