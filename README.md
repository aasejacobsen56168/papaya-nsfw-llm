# Papaya API 接入指南

把 Papaya 接到支持 **OpenAI Chat Completions** 的 AI 客户端、编辑器插件或自己的程序。

| 配置项 | 值 |
| --- | --- |
| Provider | OpenAI Compatible / OpenAI |
| Base URL | `https://llm.123vip.fans/papaya/v1` |
| Model ID | `papaya-1.0` |
| API Key | 你的 123vips API Token |
| API 协议 | Chat Completions |

## 获取 API Key

1. 打开 [123vips](https://123vips.com/)，注册或登录自己的账号。
2. 进入「接口接入」(API Access)，找到「当前 Token」。
3. 点击「显示完整」(Show full)，复制 Token 到客户端的 API Key 字段。每位用户使用自己的 Token。
4. 确认账户有足够的平台积分。请求使用 123vips 账户余额，并按实际 Token 用量结算。

请把 Token 保存到客户端的密钥设置或环境变量，避免将它提交到代码仓库、贴到公开聊天或发到 Issue。

## 接入 AI 工具

- **OpenAI 兼容客户端**：选择自定义 OpenAI 供应商，填入上表的 Base URL、Model ID 和 API Key。若有协议选项，选择 Chat Completions。若工具要求完整请求地址，填 `https://llm.123vip.fans/papaya/v1/chat/completions`。
- **Continue（VS Code / JetBrains）**：在本地 Continue 的 `config.yaml` 中，把以下条目加入已有的 `models` 列表。把占位符替换为自己的 Token 或沿用现有的密钥引用方式。[Continue 官方配置说明](https://docs.continue.dev/customize/model-providers/top-level/openai)
- **CC Switch / Codex**：Codex 使用 Responses API。使用 Papaya 时，已有的协议转换层需要把 Codex 发出的 Responses 请求转换为 Papaya 的 Chat Completions 请求。在转换层的上游填入上表参数，在 Codex 侧填写转换层提供的 Responses 地址。切换工具里能填写供应商参数，与它支持协议转换是两回事。其他仅支持 Responses 或 Anthropic Messages 的客户端同样需要对应的转换层。[OpenAI 协议说明](https://developers.openai.com/api/docs/guides/migrate-to-responses)

```yaml
models:
  - name: Papaya
    provider: openai
    model: papaya-1.0
    apiBase: https://llm.123vip.fans/papaya/v1
    apiKey: YOUR_123VIPS_API_TOKEN
    useResponsesApi: false
```

## 用 curl 验证

先在本地终端把 `PAPAYA_API_KEY` 设置为自己的 123vips Token，然后查询模型列表：

```bash
curl -fsS 'https://llm.123vip.fans/papaya/v1/models' \
  -H "Authorization: Bearer ${PAPAYA_API_KEY}"
```

发送一条付费测试请求：

```bash
curl -fsS 'https://llm.123vip.fans/papaya/v1/chat/completions' \
  -H "Authorization: Bearer ${PAPAYA_API_KEY}" \
  -H 'Content-Type: application/json' \
  -d '{"model":"papaya-1.0","messages":[{"role":"user","content":"请用一句话介绍曼谷。"}],"max_tokens":128,"stream":false}'
```

回复在 `choices[0].message.content`，用量可查看响应中的 `usage`。支持流式输出的客户端可发送 `"stream":true`。

## 常见问题

- **401**：检查 Token 是否完整，是否放进了正确的供应商配置。
- **402**：检查 123vips 账户积分是否够用。
- **404**：检查 Base URL 是否包含 `/papaya/v1`，并确认客户端请求的是 `/chat/completions`。
- **429**：减少并发，等当前请求结束后重试。

反馈接入问题时，提供工具名称、版本、HTTP 状态码和脱敏错误信息。
