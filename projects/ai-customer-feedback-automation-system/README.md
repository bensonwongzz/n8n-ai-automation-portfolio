# AI Customer Feedback Automation System

> AI 客户反馈自动化处理系统

> **This project turns raw customer feedback into structured AI analysis, priority-based routing, operational logs, and failure alerts — using n8n as the workflow orchestration layer.**

A production-like n8n workflow that receives customer feedback via Webhook, analyzes it with DeepSeek AI, prioritizes responses, and routes to email alerts or Feishu Bitable — with authentication, input validation, environment variable secret management, and failure monitoring built in.

---

## Project Overview

This workflow takes customer feedback submitted through a Webhook endpoint, validates the request with API key authentication, sends it to DeepSeek for AI-powered classification and sentiment analysis, then routes high-priority issues to email alerts and normal feedback to Feishu Bitable for persistent storage. If DeepSeek fails, the system catches the error, logs it to the error tracking table, and returns an HTTP 502 response — so failures don't go unnoticed.

Built across four iterative versions, this project demonstrates how to evolve a simple AI workflow into a more robust system with authentication, error handling, secret management, and monitoring.

---

## Business Problem

Manual customer feedback handling has several issues:

- **Slow response** — No auto-classification, each feedback must be read and categorized by hand
- **High-priority issues get buried** — Urgent complaints mixed with general suggestions, no automatic escalation
- **Feedback records are scattered** — No centralized storage, hard to track and analyze trends
- **System failures are invisible** — When DeepSeek or the API goes down, no one knows

---

## Solution

The workflow addresses these problems:

| Step | What it does |
|------|--------------|
| Webhook | Receives customer feedback via POST JSON from any external system |
| API Key Authentication | Validates `api_key` — rejects missing or wrong keys immediately |
| Input Validation | Checks `feedback_text` is present before processing |
| DeepSeek AI Analysis | Classifies feedback: `category`, `priority`, `sentiment`, `action`, `reply_draft` |
| Priority Routing | High priority → email alert; Normal priority → Feishu Bitable |
| Error Logging | Invalid requests & system failures logged to Feishu error table |
| Failure Monitoring | DeepSeek failure detected → logs error → returns HTTP 502 |
| Secret Management | All keys injected via Docker environment variables, not hardcoded |

---

## Workflow Architecture

```
Webhook (POST /customer-feedback)
  │
  ▼
Code - Validate and Normalize Input
  │  (api_key check: missing → AUTH_MISSING, wrong → AUTH_INVALID)
  │  (feedback_text check: missing → MISSING_FEEDBACK_TEXT)
  │
  ▼
IF - Is Valid Request?
  │
  ├─ False ─► Get Feishu Token (Error Log)
  │           ▼
  │         Feishu Bitable - Log Error Request
  │           ▼
  │         Respond to Webhook - Error (HTTP 400)
  │
  └─ True ─► HTTP Request - DeepSeek (Continue On Fail)
              │
              ▼
            IF - Is DeepSeek Success? (checks object = chat.completion)
              │
              ├─ False ─► Code - Build System Error Log
              │             ▼
              │           Feishu Bitable - Log System Error
              │             ▼
              │           Respond to Webhook - System Error (HTTP 502)
              │
              └─ True ─► Output Sanitization
                            ▼
                          IF - Is High Priority?
                            │
                            ├─ True ─► Send Email Alert
                            │           ▼
                            │         Respond to Webhook - Success High
                            │
                            └─ False ─► Get Feishu Token (Normal)
                                          ▼
                                        Feishu Bitable - Log Normal Feedback
                                          ▼
                                        Respond to Webhook - Success Normal
```

---

## Screenshots

| Screenshot | Description |
|------------|-------------|
| ![Workflow Overview](screenshots/01-workflow-overview.png) | Full workflow from Webhook receive to Respond nodes |
| ![DeepSeek Success Path](screenshots/02-deepseek-success-path.png) | DeepSeek returns `chat.completion`, continues to Output Sanitization and priority routing |
| ![System Error Path](screenshots/03-system-error-path.png) | DeepSeek fails → Code - Build System Error Log → Feishu Bitable - Log System Error → Respond to Webhook - System Error (HTTP 502) |
| ![Feishu Error Log](screenshots/04-feishu-error-log.png) | Error log table entries for both business errors and system errors |
| ![Feishu Normal Feedback Log](screenshots/05-feishu-normal-feedback-log.png) | Normal feedback persisted to Feishu Bitable with AI-generated fields |
| ![Business Error Path](screenshots/06-business-error-path.png) | Missing or invalid api_key returns `AUTH_MISSING` / `AUTH_INVALID` with HTTP 400 |
| ![PowerShell Test Results](screenshots/07-powershell-test-results.png) | CLI output showing high priority success, normal feedback success, and business error response |

---

## Key Features

- **Webhook Intake（Webhook 接收）** — POST JSON endpoint for external systems to submit feedback
- **Authentication（鉴权）** — API key check before any processing, prevents unauthorized access
- **Validation（输入校验）** — Ensures `feedback_text` is present, returns structured error if missing
- **AI Triage（AI 分类）** — DeepSeek analyzes category, priority, sentiment, and generates reply draft
- **Priority Routing（优先级路由）** — High priority triggers email alert; normal priority goes to Feishu
- **Feishu Bitable Logging（飞书记录）** — Feedback persisted to Feishu multidimensional table
- **Email Alert（邮件告警）** — SMTP email sent to the customer support team for high-priority issues
- **Environment Variable Secret Management（环境变量密钥管理）** — PROJECT_API_KEY, DEEPSEEK_API_KEY, FEISHU_APP_ID, FEISHU_APP_SECRET all injected via Docker env
- **Failure Monitoring（失败监控）** — DeepSeek failure detected and handled without breaking the workflow
- **System Error Logging（系统错误日志）** — System errors written to Feishu error log with HTTP 502 response

---

## Version Evolution

This project evolved across four iterations. Each version added real production concerns:

| Version | Based On | What Was Added |
|---------|----------|----------------|
| v0.1 (Project 5) | — | Webhook intake → DeepSeek AI analysis → Priority routing → Email alert / Feishu logging. First complete input→AI→output pipeline. |
| v0.2 (Project 6) | v0.1 | API key authentication, input validation, Feishu error log table, Respond to Webhook Node for conditional responses. Invalid requests rejected before hitting DeepSeek. |
| v0.3 (Project 7) | v0.2 | All secrets migrated from hardcoded values to Docker environment variables. `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` configured. |
| v0.4 (Project 8) | v0.3 | DeepSeek Continue On Fail, `IF - Is DeepSeek Success?` for failure detection, System Error path → Feishu error log → HTTP 502. Business Error vs System Error distinction. |

---

## Test Scenarios

| Scenario | Payload | Expected Result | Status |
|----------|---------|-----------------|--------|
| Missing api_key | No `api_key` field | `AUTH_MISSING`, HTTP 400 | Passed |
| Wrong api_key | `api_key: wrong-key` | `AUTH_INVALID`, logged to Feishu Error Log, HTTP 400 | Passed |
| Missing feedback_text | No `feedback_text` field | `MISSING_FEEDBACK_TEXT`, HTTP 400 | Passed |
| High priority feedback | `feedback_text` containing urgent issue | DeepSeek success → Email alert → HTTP 200 | Passed |
| Normal priority feedback | `feedback_text` containing general suggestion | DeepSeek success → Feishu Bitable → HTTP 200 | Passed |
| DeepSeek failure | Simulate API unavailability | System Error → Feishu Error Log → HTTP 502 | Passed with simulated API failure |

Test payloads and PowerShell commands are in [`tests/`](tests/).

---

## Security Notes

- **Raw workflow exports** are kept private and are not included in this public portfolio package
- **Sanitized workflow JSON** (`*.sanitized.json`) is safe to share — all secrets replaced with placeholders
- **Secrets in code**: None. All keys use `$env.*` from Docker environment variables
- **SMTP Credentials** managed via n8n Credentials, not in workflow JSON
- **Publish checklist** in `security/publish-checklist.md` must be reviewed before any release
- This is a **portfolio MVP**, not production-ready — see Limitations below

---

## Limitations

This project demonstrates production-like patterns but is **not production-ready**:

- No global Error Trigger — errors are handled within the workflow, not at the n8n instance level
- No dedicated Error Workflow — uses IF nodes instead of n8n Error Workflow feature
- No retry mechanism — DeepSeek failures are logged but not retried
- No rate limiting — any client can call the Webhook repeatedly
- No IP whitelist — no restriction on which IPs can access the endpoint
- SMTP password not migrated to environment variables — managed via n8n Credentials instead
- Error Workflow and Error Trigger concepts were studied but **not implemented** in this version

---

## What I Learned

- **A workflow is not just the happy path.** Real systems need authentication, validation, secret management, error handling, and monitoring.
- **Business errors and system errors are different.** A wrong API key (business error) and a DeepSeek API outage (system error) need different responses. Business errors return HTTP 400; system errors return HTTP 502.
- **Checking for success structure is more reliable than checking for errors.** `object = chat.completion` is stable. `$json.error` is not — a successful response can also contain an `error` key in certain cases.
- **Environment variables fix the key leak problem.** Hardcoded keys in Code nodes or HTTP Request headers leak when exporting workflow JSON. `$env.*` + Docker env injection keeps secrets out of the export.
- **Continue On Fail is useful but has trade-offs.** It lets you handle failures gracefully, but you need a reliable way to detect whether the upstream call actually succeeded.
- **This made me treat workflow automation as a system design problem, not just a node-connection exercise.**