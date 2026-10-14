# Agent Showcase

Three standalone, browser-based agent prototypes explore different high-interest directions:

| Project | Direction | What it demonstrates |
| --- | --- | --- |
| [Wayfinder](projects/browser-agent/README.md) | Browser automation | Constrained browsing, visible action traces, and approval before changes |
| [Recall](projects/memory-agent/README.md) | Agent memory | Local-first notes, source-linked retrieval, pinning, and deletion |
| [Relay](projects/workflow-studio/README.md) | Workflow orchestration | Editable agent steps, run traces, human checkpoints, and JSON export |

Open each project's `index.html` directly in a modern browser. These are honest, deterministic prototypes: they need no API key, make no external calls, and keep their demo data in the browser.

## Previous Work
我构建了一个初中数学几何题自动解答与配图 Agent。它以等腰三角形折叠、动点问题等压轴题为对象，实现“题目输入 → 长链推理 → 多情况分类 → TikZ 图形代码生成 → PDF 编译验证”的全闭环。Agent 先解析题目中的几何约束与角度关系，执行全等/相似证明、勾股方程等推理链；针对折叠后“腰垂直”“三点共线”等多分支情况，自动穷举并分别生成 LaTeX/TikZ 图形代码（含坐标精算、交点定位、尺寸标注）。代码经自动编译验证，遇到“No shape known”等错误可回溯修正。单次完整推导消耗约 50 万 tokens，已成功输出含全部情况标准化解析文档与配图，将此类题型的解答效率提升 80% 以上。
