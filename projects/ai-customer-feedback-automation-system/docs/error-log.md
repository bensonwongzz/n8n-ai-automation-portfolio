# Project 8 - Error Log

> **Version:** v0.1
> **Last Updated:** 2026-05-29

---

## Error Records

| # | Date | Node | Error Message | Cause | Fix | Status |
|---|------|------|---------------|-------|-----|--------|
| 1 | 2026-05-29 | IF - Is DeepSeek Success? | `error exists` 判断不稳定 | 最初用 `$json.error` 是否存在来判断 DeepSeek 失败，但 DeepSeek 成功返回中也可能包含 `error` 字段或 undefined 导致误判 | 改为判断 DeepSeek 成功结构：`object = chat.completion` | ✅ Resolved |
| 2 | 2026-05-29 | PowerShell 客户端 | HTTP 502 显示红字错误 | PowerShell 收到非 2xx 状态码默认显示红色错误信息 | 这是 PowerShell 客户端行为，不影响 workflow 逻辑，文档记录即可 | ⚠️ Known Issue |
| 3 | 2026-05-29 | 飞书 Error Log 表 | System Error 与 Business Error 混入同一张表 | 未区分 System Error 和 Business Error 的展示字段 | 复用原表，通过 `错误类型` 字段区分（system_error / business_error），飞书展示字段用中文名 | ⚠️ 设计决策，非 bug |

## 技术债

| # | 描述 | 影响范围 | 建议修复 |
|---|------|----------|----------|
| 1 | 使用 IF 判断代替 Error Workflow/Error Trigger | 整条失败路径 | 后续可启用 n8n 原生 Error Workflow 机制 |

## 版本历史

| 版本 | 日期 | 变更内容 |
|------|------|----------|
| v0.1 | 2026-05-29 | 初始版本：记录 `error exists` 判断不稳定的修复过程；HTTP 502 PowerShell 红字已知问题 |