# Task List: Issue #5 — 首页日期时间展示

## Task 1: 先写失败测试（红）
- **Description:** 在 `test_app.py` 增加测试，断言 `/` 渲染结果包含 `id="clock"` 时钟容器与东八区换算脚本关键片段（`8*3600*1000`）。
- **Acceptance:** 未实现时该测试失败。
- **Verify:** `python3 -m unittest test_app -v`
- **Files:** `test_app.py`
- **Scope:** XS

## Task 2: 新增时钟 DOM + CSS（绿）
- **Description:** `PAGE_HTML` 副标题下方新增 `<div id="clock" class="clock"></div>`，并补充 `.clock` 样式。
- **Acceptance:** 页面源码含时钟容器。
- **Verify:** 单元测试绿。
- **Files:** `app.py`
- **Scope:** XS

## Task 3: 新增 renderClock 与定时刷新（绿）
- **Description:** 新增 `renderClock()`：`Date.now()+8*3600*1000` → `getUTC*` 格式化 `YYYY-MM-DD 星期X HH:MM:SS` 写入 `#clock`；`renderClock(); setInterval(renderClock,1000);`。
- **Acceptance:** 页面每秒刷新东八区时间，格式正确。
- **Verify:** 单元测试绿 + 手动预览确认。
- **Files:** `app.py`
- **Scope:** XS
