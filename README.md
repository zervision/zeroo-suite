# zeroo

zeroo 是一套视频物联（摄像头 + AI）云边端套件：设备端采集推流、流媒体分发、录像回放、设备接入管理、Web 页面和桌面客户端，整条链路都在这里。

各组件是独立仓库，可以整套跑，也可以只拿其中一块。

## 仓库

| 仓库 | 是什么 | 什么时候用它 |
|---|---|---|
| [zmedia-fusion-pub](https://github.com/zervision/zmedia-fusion-pub) | 流媒体引擎（预编译二进制 + SDK + 文档） | 你要接入/分发 RTSP、RTMP、FLV、HLS、WebRTC，或者要 PS/MP4/fMP4 录像 |
| [zweb-server](https://github.com/zervision/zweb-server) | 边端设备接入与管理平台（Go 后端 + Vue 前端 + 设备代理） | 你要管一批 GB28181 / ONVIF 摄像机，做预览、回放、报警 |
| [zcloud-server](https://github.com/zervision/zcloud-server) | 云端信令与媒体分发 | 你要把多台边缘节点接到一个云端统一分发 |
| [zsmart-device](https://github.com/zervision/zsmart-device) | 海思 Hi3516CV610 设备端固件 | 你要自己做一台支持 GB28181 / ONVIF 的摄像机 |
| [zclient](https://github.com/zervision/zclient) | Windows 桌面客户端 | 你要桌面端多宫格预览、云台控制、录像回放 |

## 链路

设备（zsmart-device 或 GB28181 / ONVIF 摄像机）→ 边缘（zweb-server + zmedia-fusion）→ 云端（zcloud-server）→ 客户端（zclient 或浏览器）。

每一跳都能单独换：平台可以只接标准摄像机，客户端也可以直接用浏览器页面。视频流由播放器直连媒体引擎，平台只走信令和控制。

## 怎么开始

最常见的用法是「接几台摄像机，在浏览器或客户端看预览和回放」：

1. 从 [zmedia-fusion-pub](https://github.com/zervision/zmedia-fusion-pub) 下载对应平台的媒体引擎二进制（或按它的文档编译）。
2. 部署 [zweb-server](https://github.com/zervision/zweb-server)，按它的 README 建库、改配置、启动，然后接入一台 GB28181 或 ONVIF 摄像机。
3. 浏览器打开平台页面，或者用 [zclient](https://github.com/zervision/zclient) 登录，就能预览、云台、回放。

每个仓库的 README 里都有编译、配置、运行的具体命令。
