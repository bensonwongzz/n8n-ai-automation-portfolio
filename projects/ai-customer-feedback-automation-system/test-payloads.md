# Project 8 - Workflow Monitoring and Failure Alert v0.1

## 测试目标

- 验证 DeepSeek 成功时正常走 Output Sanitization → IF 分流
- 验证 DeepSeek 失败时走 System Error 路径（飞书 Error Log → HTTP 502）
- 验证 Business Error 仍走原 400 路径

## Webhook URL

`http://localhost:5679/webhook-test/customer-feedback`

## 测试案例 1: Correct api_key + high priority

```powershell
$body = @{
  api_key = 'YOUR_PROJECT_API_KEY'
  customer_name = 'David'
  customer_email = 'david@example.com'
  feedback_text = '我已经多次反馈，订单严重延误且无人处理，请立即联系我'
} | ConvertTo-Json -Compress

Invoke-RestMethod -Method Post -Uri 'http://localhost:5679/webhook-test/customer-feedback' -ContentType 'application/json; charset=utf-8' -Body $body
```

- 预期：DeepSeek 成功 → 邮件分支，`route` 为 `high_priority_email`

## 测试案例 2: Correct api_key + normal feedback

```powershell
$body = @{
  api_key = 'YOUR_PROJECT_API_KEY'
  customer_name = 'Emma'
  customer_email = 'emma@example.com'
  feedback_text = '产品整体不错，建议后续增加更多使用教程'
} | ConvertTo-Json -Compress

Invoke-RestMethod -Method Post -Uri 'http://localhost:5679/webhook-test/customer-feedback' -ContentType 'application/json; charset=utf-8' -Body $body
```

- 预期：DeepSeek 成功 → 飞书普通反馈表，`route` 为 `normal_feedback_feishu`

## 测试案例 3: DeepSeek failure（模拟 API 不可用）

- 手动关闭 DeepSeek API 或配置错误的 Base URL
- 或用无效 DEEPSEEK_API_KEY 触发 401

```powershell
$body = @{
  api_key = 'YOUR_PROJECT_API_KEY'
  customer_name = 'Bob'
  customer_email = 'bob@example.com'
  feedback_text = '测试 DeepSeek 失败路径'
} | ConvertTo-Json -Compress

Invoke-RestMethod -Method Post -Uri 'http://localhost:5679/webhook-test/customer-feedback' -ContentType 'application/json; charset=utf-8' -Body $body
```

- 预期：DeepSeek 失败 → IF - Is DeepSeek Success? False → 飞书 Error Log（type: system_error）→ HTTP 502
- 注意：PowerShell 收到 502 会显示红字，这是正常行为

## 测试案例 4: Missing api_key（Business Error）

```powershell
$body = @{
  customer_name = 'Alice'
  customer_email = 'alice@example.com'
  feedback_text = '订单还没收到'
} | ConvertTo-Json -Compress

Invoke-RestMethod -Method Post -Uri 'http://localhost:5679/webhook-test/customer-feedback' -ContentType 'application/json; charset=utf-8' -Body $body
```

- 预期：Business Error → HTTP 400，`error_code` 为 `AUTH_MISSING`

## 注意事项

- `YOUR_PROJECT_API_KEY` 为占位符，测试前替换为实际值
- 测试案例 3 需要模拟 DeepSeek 不可用的环境
- HTTP 502 时 PowerShell 显示红字是客户端行为，不影响 workflow