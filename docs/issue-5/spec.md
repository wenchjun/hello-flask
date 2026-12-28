# Spec: Issue #5 — 页面新增：今天的时间和日期

> Source: Issue #5 Spec（Issue Agent，评级 ready）

## Objective
在 Mood Tracker 首页（`/`，`app.py` 的 `PAGE_HTML`）显眼位置展示当前日期与时间，时区固定东八区（UTC+8），并随时间实时刷新。用户打开首页即可直观看到当前东八区日期时间。

## Tech Stack
- Python 3.12 / Flask 3.0.3
- 原生 HTML/CSS/JavaScript（内联于 `PAGE_HTML`）

## Commands
- Test: `python3 -m unittest discover -s tests -p "test_*.py"`（本仓库测试位于根目录 `test_app.py`，实际执行 `python3 -m unittest test_app -v` 或 `python -m pytest test_app.py -v`）
- Run: `python app.py`

## Project Structure
```
app.py        → Flask 应用 + 内联 PAGE_HTML 模板
test_app.py   → 单元测试（unittest）
docs/issue-5/ → 本 Issue 的需求/方案/任务文档
```

## Code Style
沿用现有内联模板风格：紧凑 CSS（无空格分隔规则），ES5 风格 `var`/`function`。展示格式：`YYYY-MM-DD 星期X HH:MM:SS`。

## Testing Strategy
`test_app.py` unittest，通过 `app.test_client()` 请求 `/` 断言页面结构；新增断言首页渲染结果包含时钟容器 `id="clock"` 及刷新脚本关键片段。

## Boundaries
- Always: 不改动既有记录/统计/列表逻辑；测试必须通过。
- Ask first: 新增后端依赖 / 新增 API。
- Never: 修改非 Issue 相关代码；把服务器本地时区作为展示依据。

## Success Criteria
- [ ] 首页副标题下方展示东八区当前日期时间。
- [ ] 秒级实时刷新，格式 `YYYY-MM-DD 星期X HH:MM:SS`。
- [ ] 服务器时区非东八区时仍展示东八区时间（前端固定 UTC+8 偏移）。
- [ ] 不影响既有心情记录、统计、列表功能。
- [ ] 所有现有测试通过。

## Open Questions
- 无
