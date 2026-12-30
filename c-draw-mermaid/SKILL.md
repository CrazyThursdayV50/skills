---
name: c-draw-mermaid
description: 用 Mermaid 画图并生成 SVG 时使用。在文档、报告或代码说明里需要流程图、时序图、架构图、状态图、ER 图等图表，或者需要把 .mmd 文件渲染成 SVG 时触发。只管怎么画图和生成 SVG，不管图表放进哪种文档。可以单独使用。
---

# Mermaid 画图

用 Mermaid 画一张图时，先写 `.mmd` 源码文件，再把它渲染成 `.svg`。

## 1. 选择图的类型

根据要表达的内容选择 Mermaid 图类型。下表列出 Mermaid 支持的图类型，括号里是 `.mmd` 文件第一行的关键字。

| 类别 | 图类型 |
| --- | --- |
| 流程和交互 | 流程图（`flowchart`）、时序图（`sequenceDiagram`）、用户旅程图（`journey`） |
| 结构和数据 | 类图（`classDiagram`）、状态图（`stateDiagram-v2`）、ER 图（`erDiagram`）、需求图（`requirementDiagram`） |
| 系统架构 | 架构图（`architecture-beta`）、C4 图（`C4Context`、`C4Container`、`C4Component`）、块图（`block-beta`） |
| 计划和整理 | 甘特图（`gantt`）、时间线（`timeline`）、思维导图（`mindmap`）、看板图（`kanban`）、Git 图（`gitGraph`） |
| 数据分析 | 饼图（`pie`）、柱状图和折线图（`xychart-beta`）、桑基图（`sankey-beta`）、象限图（`quadrantChart`）、雷达图（`radar-beta`）、树图（`treemap`） |
| 其他 | 鱼骨图（`ishikawa`）、数据包图（`packet`）、ZenUML 时序图（`zenuml`） |

标有 `beta` 的类型和较新的类型，在部分渲染器里可能还不支持。各类型的语法见 [Mermaid 官方文档](https://mermaid.js.org/intro/)。

## 2. 写 .mmd 文件

每个图表单独建一个 `.mmd` 文件。文件名由使用这张图的文档 skill 决定。

```mermaid
flowchart LR
    A[提交订单] --> B{库存充足?}
    B -- 是 --> C[扣减库存]
    B -- 否 --> D[提示缺货]
```

## 3. 渲染成 SVG

用 Mermaid 官方的命令行工具 `@mermaid-js/mermaid-cli` 渲染：

```bash
npx -y @mermaid-js/mermaid-cli -i 1-流程图-1.mmd -o 1-流程图-1.svg
```

渲染后打开 SVG 检查效果。渲染失败时，根据报错修改 `.mmd` 文件后重新渲染。

## 4. 交付

把 `.mmd` 文件和生成的 `.svg` 文件放在一起，交给使用这张图的一方。图表在文档里怎么引用、怎么命名，由对应的文档 skill 决定。

## 5. 画图质量

**画图质量注意（容易忽略，但直接影响可读性）：**

图里往往有多种指向性线条（流程走向、调用关系、数据流向等）和多种表示实体的线框（矩形、菱形、圆柱等）。画本地图时要主动控制布局，避免节点和连线挤成一团：

- **不要大量重合/遮挡**——线框互相压住、线条互相穿越交叉成一团，读者根本看不清谁连谁。实体多时主动拉大间距、分行/分区分层排布
- **适当调间隔**——节点间留足空白，让每条连线的起终点都明确可辨；密集图宁可占面积大点，也别为了紧凑牺牲可读
- **线条归类**——不同含义的线（如流程线 vs 调用线）用不同样式（实线/虚线、颜色、带箭头方向）区分，图例里说清

## 常见问题

- **把 Mermaid 代码直接写进文档**——图表无法单独维护和重新渲染；源码放在 `.mmd` 文件里
- **修改 .mmd 后没有重新渲染**——使用这张图的地方显示的仍是旧图
- **画图不控布局**——线框重合遮挡、线条交叉成一团，落地后根本看不清
