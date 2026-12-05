<p align="center">
  <img src="assets/icon.png" width="96" height="96" alt="HeyboxAI" />
</p>

<h1 align="center">HeyboxAI</h1>

<p align="center">
  小黑盒帖子 AI 总结与对话模块
</p>

## 功能

- 在帖子页右上角加入一个 `AI` 入口，跟随小黑盒深浅色主题，长按可临时隐藏
- 总结帖子正文、评论及折叠楼中楼，评论区跟随当前排序（热门 / 正序 / 倒序），并过滤无效灌水回复
- 支持自定义读取范围（仅看主楼、指定楼层数或全帖）并进行多轮追问
- 支持流式输出和随时停止生成，历史对话自动保存在本地
- 内置常见服务商预设与自定义 OpenAI 兼容接口，可直接拉取模型列表和测试连接

## 使用

1. 安装 APK（无桌面图标），在 LSPosed 中启用模块并勾选「小黑盒」，重启小黑盒
2. 打开任意帖子，点击右上角 **AI** 按钮，在设置中填入 API Key 即可

接口支持标准 OpenAI 格式（`/v1/chat/completions`），可直连官方或使用自定义中转站

## 致谢

- 感谢 [FluxDo](https://github.com/Lingyan000/fluxdo) 项目带来的启发
- 感谢 [libxposed](https://github.com/libxposed) 现代 Xposed API 框架
- 感谢 [Markwon](https://github.com/noties/Markwon) 提供的 Markdown 原生渲染支持

## 开源协议

本项目采用 [GPL-3.0](LICENSE) 协议开源

## 免责声明

1. 本项目仅供 Android 逆向技术交流、Xposed 框架开发学习与个人自用，请勿在小黑盒站内发帖宣传。
2. 模块仅在用户设备端调用宿主公开帖子及评论接口，相关配置、历史记录与 API Key 均仅存储于本地，不经过任何作者服务器；请遵循社区规范，合理控制使用频率。
3. 使用本模块调用第三方接口产生的费用，以及可能触发的相关账号风控，均由使用者自行承担。
