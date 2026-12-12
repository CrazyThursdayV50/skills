---
name: design-language
description: >
  iGroup 设计师做平面 UI、交互、设计规范或 DESIGN.md 时使用。
  每个产品在画平面稿和交互稿之前，先在产品仓库根目录写 DESIGN.md。
  结构对齐 VoltAgent/awesome-design-md 的 DESIGN.md 样本：文首 YAML token，正文用 token 名引用并保留色值。
---

# 设计语言（DESIGN.md）

iGroup 设计师在画平面 UI、交互稿、设计规范，或写 `DESIGN.md` 时用本 skill。

每个产品在画平面稿和交互稿之前，先在该产品仓库根目录写一份 `DESIGN.md`。`AGENTS.md` 管怎么建，`DESIGN.md` 管看起来、用起来怎样。平面稿、交互稿和前端实现都按这一份写。

没有产品文档和需求原型时，不自己补产品范围。缺口报给项目经理和派发任务的私人助理。

## 来源

写法来自 [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) 的 `DESIGN.md` 样本。目录是 `design-md/<brand>/DESIGN.md`。已读过正文的是 `design-md/stripe/DESIGN.md` 和 `design-md/notion/DESIGN.md`。

该仓库没有 `SKILL.md`，也没有可被 `openclaw skills install` 安装的 skill 目录。它是样本集合，不是 skill。

样本里的色值、字体、口号、品牌动作属于那些品牌。不要抄进 iGroup 产品。下面只取结构、token 写法和「用在哪里 / 禁止用在哪里」的写法。iGroup 产品的色值和字体只来自该产品已经确认的材料；还没确认的放进「已知缺口」。

## 何时写、交给谁

1. 读完产品文档（背景、目标、范围和明确不做的事、用户场景、功能与异常、非功能要求、验收标准）和原型之后，先写 `DESIGN.md`，再画平面 UI 和交互稿。
2. 平面稿和交互稿里的颜色、字号、间距、圆角、组件名，必须能在 `DESIGN.md` 里找到同名 token 或组件名。对不上就改稿或改 `DESIGN.md`，不私下改产品范围。
3. 交互稿覆盖跳转和反馈，以及空、加载、成功、失败、禁用。这五类在 `DESIGN.md` 里写成可执行规则。样本里没有的状态标成已知缺口，不要编造。
4. 前端按 `DESIGN.md`、平面稿和交互稿实现。设计或接口对不上时提出，不改产品范围。

## 文首 YAML

样本正文以 YAML 开头，不是只写散文提纲。iGroup 的 `DESIGN.md` 同样以 YAML 开头，至少包含这些键。值只填本产品已经确认的内容；未确认的键不要填别的品牌的色值或字体。

```yaml
version: alpha
name: <产品名>-design
description: <一两句：这个产品看起来、用起来的可识别动作。不写「简洁、高级、现代」。>

colors:
  primary: "#------"          # 主操作填充。写角色，不按色相堆砌
  on-primary: "#------"
  ink: "#------"              # 正文
  ink-mute: "#------"         # 辅助文字
  canvas: "#------"           # 页面底
  surface: "#------"          # 抬起的表面
  hairline: "#------"         # 1px 分割
  semantic-success: "#------" # 未在产品里确认就不要写，改放到已知缺口
  semantic-error: "#------"

typography:
  display:
    fontFamily: "<本产品字体>, <回退>, system-ui, sans-serif"
    fontSize: 32px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 0
  body-md:
    fontFamily: "<本产品字体>, <回退>, system-ui, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  button-md:
    fontFamily: "<本产品字体>, <回退>, system-ui, sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0

spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px

rounded:
  sm: 6px
  md: 8px
  lg: 12px
  pill: 9999px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 8px 16px
  button-primary-disabled:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink-mute}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 8px 16px
```

上面的 `#------` 和字号是占位，不是色板。数字、字体族、圆角档只在本产品材料里出现过才写进正式文件。间距用一套刻度（样本常见 4 的倍数）。组件条目用稳定名字，字段对齐样本：`backgroundColor`、`textColor`、`typography`、`rounded`、`padding`。具名状态另开一条（如 `button-primary-pressed`、`button-primary-disabled`、`text-input-focused`），不要在同一条里写「或」。

金额、表格数字需要对齐时，在对应 typography 上加 `fontFeature: tnum`。样本里 Stripe 这样做，Notion 的正文字体族写的是 Notion Sans、没有单独的回退行；iGroup 必须写字体族和回退。

## 正文怎么写

正文用 token 名字引用，并在括号里保留色值，例如 `{colors.primary}`（`#1a1a1a`）。同一颜色后文不再另写一套字面值。

章节对齐样本，顺序如下。某一节在本产品里还没有材料，整节改成一句「已知缺口」，不要用 Stripe、Notion、Apple 或其他品牌的参数填上。

1. **Overview。** 先写一个能认出来的动作（一屏几个实心主按钮、表面怎么分工、字重和字距的特征）。再列 5–8 条关键特征。不写「简洁、高级、现代」。
2. **Colors。** 按角色分：Brand & Accent、Surface、Text、Semantic。每个颜色写清用在哪里、禁止用在哪里。强调色只给主操作或关键数据，并写明一屏最多几个实心主按钮。样本里 Stripe 的营销页没有单独的成功/失败色，Semantic 一节写明「不在这套里」；Notion 有 `semantic-success` / `semantic-warning` / `semantic-error`。iGroup 产品没确认语义色时，不发明，放进已知缺口。
3. **Typography。** Font Family 写字体族、字重和回退。Hierarchy 用表：token、字号、字重、行高、字距、用在哪一层。至少覆盖展示、标题、正文、按钮、辅助文字。Principles 写可核对的规则（哪一层不许升字重、数字是否用 `tnum`）。
4. **Layout。** Spacing System 列出 token 和像素。Grid & Container 写容器宽度和栅格。Whitespace Philosophy 写用对齐和间距分层，不用套娃边框。
5. **Elevation & Depth。** 只写本产品看得到的层级。没确认阴影参数就标缺口。
6. **Shapes。** Border Radius Scale：token、像素、用在按钮 / 输入 / 卡片的哪一档。
7. **Components。** 每个组件是配方：几何、内边距、颜色、字级、边框，并引用 token。至少覆盖本产品原型里出现的按钮、输入、卡片、导航。具名状态写具体变成哪组 token，不写「稍微深一点」。
8. **Do's and Don'ts。** 可核对的禁令。例如：不要新增未定义的强调色；不要把主色当正文色；不要把按钮改成另一套圆角。从产品文档的「明确不做」里再摘几条。
9. **Responsive Behavior。** 断点、触控热区、导航和主按钮如何收、图片如何裁。材料里没有断点就标缺口。
10. **Iteration Guide。** 一次只改一个组件；引用组件名和 token；新变体另开 `components` 条目；改完可对 `DESIGN.md` 做结构检查（样本写的是 `npx @google/design.md lint DESIGN.md`）。
11. **Known Gaps。** 没看到或还没确认的页面、token、状态放这里。不要假装已经定义。

## 五类状态

样本对空、加载、成功、失败、禁用并不完整。Stripe 正文写了按下（`button-primary-pill-pressed`）和输入焦点，营销页 Semantic 写明没有单独的成功/失败色，也没有 Known Gaps 节。Notion 有 Known Gaps，并写明表单校验的成功态没有抽到；主按钮禁用若样本里写了，按样本记成「底改为哪条 token」，没写到的不要补。

iGroup 必须覆盖这五类。组件节和交互稿都要有：

| 状态 | 要写清的内容 |
| --- | --- |
| 空 | 没有数据时展示什么、不展示什么 |
| 加载 | 主操作进行中如何占位，是否禁止重复提交 |
| 成功 | 反馈放在哪，是否离开当前屏 |
| 失败 | 文案放在哪，用哪条语义色，主操作能否重试 |
| 禁用 | 不可点；背景、边框或文字改为哪组 token，和可点状态可区分 |

原型或样本里没有的那一类，在 Known Gaps 写「未看到」，并报给项目经理。不要用别的品牌的色值补上。

## 最少骨架

```markdown
---
version: alpha
name: <产品名>-design
description: <可识别的动作>
colors: { }
typography: { }
spacing: { }
rounded: { }
components: { }
---

# <产品名> DESIGN.md

## Overview
## Colors
### Brand & Accent
### Surface
### Text
### Semantic
## Typography
### Font Family
### Hierarchy
### Principles
## Layout
### Spacing System
### Grid & Container
### Whitespace Philosophy
## Elevation & Depth
## Shapes
## Components
### Buttons
### Inputs & Forms
### Cards & Containers
### Navigation
### 空、加载、成功、失败、禁用
## Do's and Don'ts
### Do
### Don't
## Responsive Behavior
## Iteration Guide
## Known Gaps
```

`colors` 等空对象只出现在这份 skill 的骨架里。写进产品仓库的 `DESIGN.md` 必须填本产品已确认的 token；填不上的不要留空对象冒充，改写进 Known Gaps。

## 交出去之前

- 文首 YAML 有 `version`、`name`、`description`、`colors`、`typography`，以及间距、圆角和本产品用到的组件 token。
- 正文引用 token 名，并保留色值。
- 每个颜色写了用在哪里、禁止用在哪里。
- 字体写了族、回退和层级（字号、字重、行高、字距）。
- 组件是可执行配方，状态是具名的。
- 空、加载、成功、失败、禁用五类要么有规则，要么在 Known Gaps 里。
- 全文没有 Stripe、Apple、Notion 或其他品牌的色值、字体、口号。
- 改产品范围、增删功能，回到产品经理。`DESIGN.md` 只记录已经确认的界面语言。
