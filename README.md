# Papaya 1.0 接入指南

Papaya 1.0 是一款支持 **NSFW 成人向内容**的语言模型，可用于围绕成人题材的对话、文本创作和图片理解。成人向功能面向年满 18 岁的用户，使用时请遵守平台规则。

**[前往 Fans 接口接入 · 获取 API Key](https://123vip.fans/#access)**

## 获取 API Key

1. 打开 [123vip.fans「接口接入」](https://123vip.fans/#access)，注册或登录。
2. 在页面的「当前 Token」处显示并复制自己的 API Token。
3. 把 Token 填到 AI 工具的 API Key 字段。调用按实际用量扣除账户积分。

## 接入 AI 工具

在 Continue 等支持自定义 **OpenAI Chat Completions** 的工具中，添加一个 OpenAI 兼容供应商并填写以下配置。

| 配置项 | 填写内容 |
| --- | --- |
| Base URL | `https://llm.123vip.fans/papaya/v1` |
| Model ID | `papaya-1.0` |
| API Key | 从 Fans「接口接入」复制的个人 Token |
| API 协议 | Chat Completions |

如果工具要求填写完整的请求地址，在 Base URL 后加上 `/chat/completions`。如果使用 Codex 等发送 Responses 请求的工具，请通过支持 Responses → Chat Completions 的转换层接入。

查看 Papaya 的站内 API 参数和示例，请在 [Fans「接口接入」](https://123vip.fans/#access) 的文档目录中打开「语言模型」→ **Language Models** → **Papaya 1.0**。
