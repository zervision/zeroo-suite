# zeroo vision

zeroo vision 是一套视频物联（摄像头 + AI）云边端套件：设备端采集推流、流媒体分发、录像回放、设备接入管理、Web 页面和桌面客户端，整条链路都在这里。

## 做什么的

把摄像头从接入到看画面、录像、回放整条链路做通。设备可以是自己做的板子，也可以是现成的 GB28181 / ONVIF 摄像机；看画面可以是浏览器，也可以是 Windows 客户端。各组件是独立仓库，可以整套跑，也可以只拿其中一块。

## 有什么

| 仓库 | 是什么 | 什么时候用它 |
|---|---|---|
| [zmedia-fusion-pub](https://github.com/zervision/zmedia-fusion-pub) | 流媒体引擎（预编译二进制 + SDK + 文档） | 你要接入/分发 RTSP、RTMP、FLV、HLS、WebRTC，或者要 PS/MP4/fMP4 录像 |
| [zweb-server](https://github.com/zervision/zweb-server) | 边端设备接入与管理平台（Go 后端 + Vue 前端 + 设备代理） | 你要管一批 GB28181 / ONVIF 摄像机，做预览、回放、报警 |
| [zcloud-server](https://github.com/zervision/zcloud-server) | 云端信令与媒体分发 | 你要把多台边缘节点接到一个云端统一分发 |
| [zsmart-device](https://github.com/zervision/zsmart-device) | 海思 Hi3516CV610 设备端固件 | 你要自己做一台支持 GB28181 / ONVIF 的摄像机 |
| [zclient](https://github.com/zervision/zclient) | Windows 桌面客户端 | 你要桌面端多宫格预览、云台控制、录像回放 |

## 优势

- 协议走标准：GB28181、ONVIF、RTSP、RTMP、WebRTC，设备可以混接，播放器也可以换
- 媒体引擎自研：一个进程管接入、分发、录像、回放，WebRTC 和 TURN 都内置，不依赖 coturn、SRS、mediasoup
- 同一份引擎从云端跑到摄像机上：Hi3516CV610 板端直接跑，设备端 GB28181 / ONVIF 注册、预览、回放整条链路是通的
- 控制面和视频分离：平台只管设备和信令，视频由播放器直连媒体引擎，平台不搬运、不转码
- 每跳可替换：设备、边缘、云端、客户端各自独立仓库，设备可以只接标准摄像机，客户端也可以直接用浏览器页面

## 怎么开始

最常见的用法是「接几台摄像机，在浏览器或客户端看预览和回放」：

1. 从 [zmedia-fusion-pub](https://github.com/zervision/zmedia-fusion-pub) 下载对应平台的媒体引擎二进制（或按它的文档编译）。
2. 部署 [zweb-server](https://github.com/zervision/zweb-server)，按它的 README 建库、改配置、启动，然后接入一台 GB28181 或 ONVIF 摄像机。
3. 浏览器打开平台页面，或者用 [zclient](https://github.com/zervision/zclient) 登录，就能预览、云台、回放。

链路是：设备（zsmart-device 或 GB28181 / ONVIF 摄像机）→ 边缘（zweb-server + zmedia-fusion）→ 云端（zcloud-server）→ 客户端（zclient 或浏览器）。每个仓库的 README 里都有编译、配置、运行的具体命令。

## 许可

MIT，见 [LICENSE](LICENSE)。Copyright (c) 2026 chenqianwu (Zeroo Vision)。
