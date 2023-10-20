**[川虎Chat](https://github.com/GaiZhenbiao/ChuanhuChatGPT)** (Chuanhu Chat)[<sup id="footnote-1">1</sup>](#fn1) 为 ChatGPT / ChatGLM / LLaMA / StableLM / MOSS 等多种 LLM 提供了一个轻快好用的Web图形界面和众多附加功能。


**目前支持模型**：
| API 调用模型 | 备注 | 本地部署模型 | 备注 |
| :---: | --- | :---: | --- |
| [ChatGPT(GPT-4)](https://chat.openai.com) | 支持微调 gpt-3.5 | [ChatGLM](https://github.com/THUDM/ChatGLM-6B) ([ChatGLM2](https://github.com/THUDM/ChatGLM2-6B)) |
| [Azure OpenAI](https://azure.microsoft.com/en-us/products/ai-services/openai-service) |  | [LLaMA](https://github.com/facebookresearch/llama) | 支持 Lora 模型 
| [Google PaLM](https://developers.generativeai.google/products/palm) | 不支持流式传输 | [StableLM](https://github.com/Stability-AI/StableLM)
| [讯飞星火认知大模型](https://xinghuo.xfyun.cn) |  | [MOSS](https://github.com/OpenLMLab/MOSS)
| [Inspur Yuan 1.0](https://air.inspur.com/home) |  | [通义千问](https://github.com/QwenLM/Qwen/tree/main)
| [MiniMax](https://api.minimax.chat/) | 
| [XMChat](https://github.com/MILVLG/xmchat) | 不支持流式传输
| [Midjourney](https://www.midjourney.com/) | 不支持流式传输
| [Claude](https://www.anthropic.com/) | 

<br />

**以下内容仅仅是一些精简的描述。如果您想了解更多细节，请您点击相关的超链接。**

更多细节请查看 wiki 目录进入具体页面查看。

## 使用教程

**川虎Chat** 可以一键轻松部署在 Hugging Face 上，同时，您也可以在本地计算机或远程服务器上部署本程序。我们还提供了 Docker 镜像。<br />
参见：[[安装教程|使用教程#安装教程]]

**川虎Chat** 具有丰富的配置项，同时支持多个开源大语言模型。我们提供了自动更新等诸多使用技巧。<br />
参见：[[使用教程|使用教程#使用教程]]

**川虎Chat** 拥有许多实用功能，包括渲染LaTeX、联网搜索、切换源输出与markdown渲染显示等，您还可以细致地调整大语言模型的各种高级参数，让你得到满意的回答。<br />
参见：[[使用教程|使用教程#功能说明]]

## 常见问题

如果您有各种问题或疑虑，请首先在此处查看。该页面提供了一些常见问题的解答、故障排除和已知问题的信息。

参见：[[常见问题]]

## 反馈与贡献

我们欢迎任何形式的贡献！这是一份简短的社区贡献指南：[如何做出贡献？](https://github.com/GaiZhenbiao/ChuanhuChatGPT/blob/main/.github/CONTRIBUTING.md)

如果您在使用过程中遇到任何问题，在反馈前，可以优先考虑：

- 在本 wiki 的[[常见问题]]中查找您的问题
- 前往 GitHub Issues [检索同类反馈](https://github.com/GaiZhenbiao/ChuanhuChatGPT/issues?q=)
- 前往 GitHub Discussions [发起讨论](https://github.com/GaiZhenbiao/ChuanhuChatGPT/discussions/new/)
- 前往 GitHub Issues [报告问题或故障](https://github.com/GaiZhenbiao/ChuanhuChatGPT/issues/new/choose)
- 前往 GitHub Issues [请求新功能](https://github.com/GaiZhenbiao/ChuanhuChatGPT/issues/new?labels=feature+request&template=feature-request.yml&title=%5B功能请求%5D%3A+)

如果您有能力并希望帮助开发，那再好不过了！请参考[[提交代码指南|贡献指南]]。

> **Note**
> 
> We would greatly appreciate it if you could help contribute a translation. Please refer to [[Localization]] page for more information.

## 使用许可、二次开发与引用

**川虎Chat** 基于GPL3.0协议开源，您被允许在GNU通用公共许可协议的约束下对其进行再发布及修改。

参见：[[使用许可]]

## 更新日志

该页面列出了 **川虎Chat** 截至目前的所有历史版本和提交。

参见：[[更新日志]]

-----

1. <span id="fn1"></span> 本项目原名为“川虎ChatGPT”，自V3起加入了其他LLM支持，改名为“**川虎Chat**”。<br>（我们还发现很多用户习惯使用“~~川虎GPT~~”等类似的错误名称，但项目其实叫“**川虎Chat**”。）[↩︎](#footnote-1)