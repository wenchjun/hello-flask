# Implementation Plan: Issue #5 — 首页日期时间展示

## Overview
在 `app.py` 的 `PAGE_HTML` 副标题下方新增 `#clock` 元素与 CSS，内联 JS 基于 `Date.now()` 加固定 `+8h` 偏移计算东八区时间并每秒刷新，不依赖服务器本地时区。同步在 `test_app.py` 补充首页含时钟容器的断言。

## Architecture Decisions
- 时区实现：前端 JS 固定 UTC+8 偏移（而非服务端 `datetime`），满足实时刷新且不受服务器本地时区影响。
- 时间换算：`Date.now()` 返回 UTC epoch 毫秒，加 `8*3600*1000` 后用 `getUTC*` 取分量，等价于东八区墙钟时间；东八区无夏令时，固定偏移正确。
- 刷新方式：`setInterval(renderClock, 1000)` 局部刷新，无整页闪烁。
- 展示位置：副标题 `<p class="sub">` 下方，显眼且不破坏排版。

## Task List

### Phase 1: 契约（红）
- [x] Task 1: 在 `test_app.py` 增加「首页包含时钟容器与刷新脚本」失败测试

### Phase 2: 实现（绿）
- [x] Task 2: `app.py` 新增 `#clock` DOM + `.clock` CSS
- [x] Task 3: `app.py` 新增 `renderClock()` 与 `setInterval` 初始化

### Checkpoint: 完成
- [ ] 全部测试通过（含新增时钟断言）
- [ ] 既有记录/统计/列表逻辑未受影响
- [ ] Ready for review

## Risks and Mitigations
| Risk | Impact | Mitigation |
|------|--------|------------|
| 客户端时钟偏差 | Low | 以客户端时间 + 固定偏移；后续可扩展服务端时间 |
| DOM 改动破坏布局 | Low | 仅新增元素与样式，不改既有结构 |
| 固定偏移遇夏令时 | Low | 东八区无夏令时 |

## Open Questions
- 无
