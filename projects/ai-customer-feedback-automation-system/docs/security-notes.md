# Security Notes

> AI Customer Feedback Automation System — Portfolio Edition

## Secret Management

All secrets in this project are managed through **Docker environment variables**, not hardcoded in workflow nodes:

| Variable | Purpose |
|----------|---------|
| `PROJECT_API_KEY` | Webhook API key authentication |
| `DEEPSEEK_API_KEY` | DeepSeek Chat API |
| `FEISHU_APP_ID` | Feishu Open Platform app ID |
| `FEISHU_APP_SECRET` | Feishu Open Platform app secret |
| `N8N_BLOCK_ENV_ACCESS_IN_NODE` | Set to `false` to allow `$env.*` access from n8n nodes |

## Workflow JSON

- **`workflow.sanitized.json`** — Safe to share. All secrets replaced with `YOUR_*` placeholders.
- **Raw workflow exports** are kept private and are not included in this public portfolio package

## Known Security Gaps

This is a **portfolio MVP**, not production-ready:

- SMTP password is managed via n8n Credentials, not environment variables
- No rate limiting on the Webhook endpoint
- No IP whitelist
- No global Error Trigger
- No dedicated Error Workflow

## Publish Checklist

Before publishing this repository:

- [x] Confirm no hardcoded real secrets in any committed file
- [x] Confirm `workflow.sanitized.json` contains only `YOUR_*` placeholders
- [x] Confirm `.gitignore` excludes raw workflow directories
- [x] Review `security/publish-checklist.md` in the full project for additional checks

## Codex Scan Result

- Date: 2026-05-29
- Result: ✅ Passed — No real sensitive values detected in sanitized files
- Note: `Authorization` header uses expression `{{ 'Bearer ' + $env.DEEPSEEK_API_KEY }}`, no hardcoded token