# icon-design-zh

改自 [`Jaksenc/icon-design`](https://github.com/Jaksenc/icon-design)（1,160★，MIT，2026-12-09）。

原版是给 Claude Code / Codex / Cursor 用的图标技能：先定家族规则，再画 SVG，自带 `icon_tool.py audit` 查结构。这个中文版把它的规矩压成**一页纸**：一张「家族约定」默认表、四句挑符号、几句画法、六条自检、三件交付物。

## 默认约定

| 项 | 值 |
|---|---|
| viewBox | 0 0 24 24，图形留 2–22 |
| stroke-width | 1.5，整套一致 |
| 端点 | round |
| 颜色 | stroke="currentColor"，fill="none" |
| 结构 | 只用 path/circle/rect/line；无 text、无 id、无 style |

## 实测（2026-12-27）

同一句需求：「给记账 App 底部导航做 4 个图标：首页、账单、预算、设置，24px 网格线条风」。A/B 两模型，裸写 vs 装本技能：

| 指标 | 裸写 A | 裸写 B | 装 A | 装 B |
|---|---|---|---|---|
| stroke-width | 1.8 | 2.0 | 1.5 | 1.5 |
| 「设置」符号 | 齿轮（路径 229 字符） | 齿轮（415 字符） | 三根滑杆（44 字符） | 三根滑杆（9 个 rect/line） |
| 「预算」符号 | 饼图 | 饼图 | 钱包 | 钱包 |
| 有家族约定 / 自检表 | 无 / 无 | 无 / 无 | 有 / 有 | 有 / 有 |
| 官方 audit findings | 0 | 0 | 0 | 0 |

官方 `audit` 两边都 0 个问题；墨量离散度也没赢（装 A 反而更散）。能说的差别只有两条：守没守约定、符号挑得省不省事。边界：1 个需求、2 个模型、每组 1 次，「好看」是主观判断。
