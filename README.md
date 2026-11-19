<div align="center">
  <img width="500" alt="logo_readme" src="https://github.com/user-attachments/assets/e4e6f65e-98ac-4007-8d60-a012af7cf6e1" />
</div>

## 这是什么

6000 行代码实现一个极简轻量的视频流媒体管理平台

功能：

- 支持 RTSP/RTMP/HLS(HTTP) 等源地址拉流接入、观看、持久化保存
- 支持 RTSP/RTMP/RTP 等协议的推流接入、观看
- 支持接入流分发 RTSP/RTMP/WebRTC/HLS/HLS-fMP4/HTTP-TS/HTTP-fMP4 等协议
- 支持接入流 1x1、2x2、3x3 分屏播放
- 支持接入流本地录制、回放、下载、自动清理等功能

截图：

<table>
    <tr>
        <td ><center><img src="assets/login.png" >登录页面</center></td>
        <td ><center><img src="assets/home.png" >首页</center></td>
    </tr>
    <tr>
        <td ><center><img src="assets/pull-stream.png" >拉流接入</center></td>
        <td ><center><img src="assets/video-wall.png" >分屏播放</center></td>
    </tr>
</table>

🤔 StreamUI 重在流管理，暂不支持 ONVIF、GB28181 设备的识别、流接入、云台控制，这些功能请参考 [wvp-GB28181-pro](https://github.com/648540858/wvp-GB28181-pro)

👨‍🏫 StreamUI 是《流媒体开发入门》参考项目，帮助学生快速理解前端、后端与流媒体的协作方式

💪 StreamUI 是 [ZLMediaKit](https://github.com/ZLMediaKit/ZLMediaKit) 推荐项目之一，并成为 ZLMediaKit 内嵌 Web 管理页面技术参考，详情见：[ZLMediaKit的python技术演进规划](https://mp.weixin.qq.com/s/Iw2u_MhZLAD_8peGM5QHxw)

## 30 秒跑起来

环境需装好 Docker Compose

```bash
# clone 本项目
git clone https://github.com/lmk123568/StreamUI.git
# docker 启动
cd StreamUI/docker
docker compose up -d
```

运行后，浏览器打开 `http://{本机IP}:10800`，默认密码为 `streamui`，你可以在 [login.html](./frontend/login.html) 中更改它

首次启动后，建议先进入 [基础配置] 页面，根据业务需要修改配置

- **按需转发**：省带宽，但第一个观众要等转发流起来


- **不需要的协议关掉**：比如不分发 RTMP，就关掉，少一路转码损耗

- **GOP 缓存**：调大播放更平滑、事件回溯窗口更长，代价是吃内存

- **HLS 切片时长**：太长首屏慢，太短请求碎

更多选项深入研究请参考 ZLMediaKit 的 [配置](https://github.com/ZLMediaKit/ZLMediaKit/tree/master/conf)

## 碎碎念

StreamUI 中 Stream 取自 [ZLMediaKit](https://github.com/ZLMediaKit/ZLMediaKit) 流概念，UI 取自 [Layui](https://github.com/layui/layui)。

UI 设计上，以蓝绿色（`#16baaa`）为主色调，秉持 “简洁、易用、可扩展” 的理念，在代码复杂度与功能实现之间不断权衡取舍，执着追求极简之美。

技术栈上，前端未采用 Vue、React 等重量级框架，后端也避开了功能繁杂的 Java Spring 体系，转而选用轻量级的 Layui 与 FastAPI 组合，整体架构简洁清晰，易于理解和二次开发。

代码结构如下所示：

```bash
├── backend
│   ├── db  # 数据库
│   ├── main.py  # 接口
│   ├── scheduler.py  # 定时任务
│   └── utils.py  # 工具函数 
│
├── frontend
│   ├── assets  # 静态资源
│   ├── index.html  # 主页面
│   ├── login.html  # 登录页面
│   └── pages
│       ├── home.html  # 首页概览
│       ├── playback.html  # 录像回放
│       ├── pull-stream.html  # 拉流接入
│       ├── settings.html  # 基础配置
│       ├── push-stream.html  # 推流接入
│       └── wall.html  # 分屏展示
```

整体架构如下所示：

<p style="margin: 10px 0px" align="center">
  <img src="assets/arch.png" alt="framework" style="width: 40%" />
</p>

你可以根据自己的需求，搭配 AI 在 StreamUI 的基础上添加新的功能或修改现有功能（如添加 ONVIF、GB28181 设备的识别、流接入、云台控制等）

## License

[MIT](./LICENSE)
