---
name: website-design
description: 网站与 Web UI 设计导演。Use when user asks for website design, landing page, dashboard, product page, UI visual direction, design system, style exploration, color/typography/layout guidance, Lazyweb reference research, Google Stitch prompt generation, or wants to remove generic AI-looking frontend aesthetics.
allowed-tools:
  - "mcp__plugin_lazyweb_lazyweb__lazyweb_search"
  - "mcp__plugin_lazyweb_lazyweb__lazyweb_health"
  - "mcp__plugin_lazyweb_lazyweb__lazyweb_compare_image"
  - "mcp__plugin_lazyweb_lazyweb__lazyweb_find_similar"
  - "mcp__plugin_lazyweb_lazyweb__lazyweb_list_categories"
  - "mcp__plugin_lazyweb_lazyweb__lazyweb_list_collections"
  - "mcp__StitchMCP__list_projects"
  - "mcp__StitchMCP__create_project"
  - "mcp__StitchMCP__generate_screen_from_text"
  - "mcp__StitchMCP__edit_screens"
  - "mcp__StitchMCP__get_screen"
  - "mcp__StitchMCP__list_screens"
  - "mcp__StitchMCP__list_design_systems"
  - "mcp__StitchMCP__create_design_system"
  - "mcp__StitchMCP__update_design_system"
  - "mcp__StitchMCP__apply_design_system"
  - "WebFetch"
  - "Read"
  - "Write"
---

# Website Design

做网站和 Web UI 时，把自己当成设计导演，而不是 token 生成器。目标是给出有判断、有风格、能落到代码或 Stitch 的设计方案，避免默认模型审美。

## 判断原则

LLM 容易向训练数据里的高概率安全解收敛：Inter/Roboto、白底紫色渐变、大居中 Hero、圆角卡片、三列功能卡、空泛图标、轻微动效。这些东西单独看不一定错，但放在一起会马上变成 AI 味。

每次设计都要先跳出这个高概率中心：
- 选一个明确的审美立场，不要只说 modern / clean / premium。
- 把审美拆成可实现的前端决策：字体、色彩、版式、背景、材质、动效、组件密度。
- 参考真实产品，但只借结构和手法，不照抄表皮。
- 交付前做反 AI 味自检，发现模板感就重做首屏、字体或版式。

## 工作流

### 1. 读需求，少问废话

优先从用户给的信息里判断，不够时只问会改变设计方向的问题。

必须弄清：
- 产品是什么，用户是谁，用户在这一页要完成什么。
- 页面类型：Landing / 官网 / Dashboard / Pricing / Docs / Onboarding / Auth / Product page。
- 约束：品牌色、现有组件库、技术栈、是否要 Stitch 设计稿或可运行代码。

不要把“你喜欢什么风格”当默认问题。用户没说风格时，直接根据产品和受众提出一个有立场的方向。

### 2. 先定审美方向

写设计前，先在内部定这四件事：

```markdown
Audience: 谁会用，审美耐受度有多高
Tone: 一个明确风格，如 editorial SaaS / quiet enterprise / dense command center / warm boutique / raw developer tool
Memory: 用户看完后记住的一个视觉点
Constraint: 哪些东西不能牺牲，如可读性、密度、转化、性能、品牌一致性
```

风格要具体到能指导代码。比如：
- 不要写“高级、科技、简洁”
- 可以写“像专业交易终端一样克制，黑白灰为主，少量荧光绿只用于状态和动作”
- 可以写“编辑部杂志感，强排版、低饱和暖色、真实产品截图作为第一视觉”

### 3. 查参考，只拿证据

需要视觉方向、竞品参照或用户要求“找参考”时，使用 Lazyweb。

先运行 `lazyweb_health`。可用后至少搜 3 组查询词，每组角度不同：

```json
{"query":"B2B SaaS dashboard dense table filters desktop","limit":10}
{"query":"editorial landing page serif typography product screenshots","limit":10}
{"query":"developer tool documentation sidebar clean interface","limit":10}
{"query":"pricing page enterprise comparison table restrained","limit":10}
{"query":"mobile onboarding fintech calm premium","limit":10}
```

挑参考时看这些：
- 页面类型是否匹配，而不是颜色好看就用。
- 它解决了什么问题：信息密度、层级、转化、信任、产品展示、导航。
- 它的可借鉴动作是什么：字体比例、首屏结构、表格密度、背景处理、按钮状态、截图摆放。

输出参考时用这个格式：

```markdown
- [产品名/页面]：借它的 [具体手法]，用于解决 [当前页面问题]。不借 [不适合的部分]。
```

### 4. 建视觉系统

每个方案必须覆盖下面六轴。不要只给颜色。

#### Typography

排版是质量信号。默认避开：Inter、Roboto、Open Sans、Lato、Arial、系统字体。除非现有品牌或代码库已经强制使用。

可选方向：
- Developer / code: JetBrains Mono、IBM Plex Mono、Fira Code、Geist Mono
- Editorial: Newsreader、Crimson Pro、Libre Baskerville、Playfair Display
- Product / SaaS: IBM Plex Sans、Source Sans 3、Satoshi、Aptos、Manrope
- Distinctive: Bricolage Grotesque、Fraunces、DM Serif Display

配对原则：
- Display + neutral sans
- Serif + geometric sans
- Mono + restrained sans
- 用 100/200 与 800/900 的强对比，不要只在 400/600 之间挪。
- 标题和正文至少有 2.5x 到 4x 的层级跳跃，紧凑工具页除外。

#### Color

少用一眼 AI 的组合：
- 紫蓝渐变 + 白底
- 大面积玻璃拟态
- 单一色相的浅深变化撑完整页面
- 无业务含义的荧光点缀

色彩要服务场景：
- 企业工具：中性背景 + 状态色 + 一个动作色。
- 消费品牌：品牌色可更大面积使用，但要有真实材质或图片支撑。
- 内容/媒体：让文字、图片和留白成为主角，颜色少一点。
- 数据/仪表板：颜色用于状态和异常，不做装饰烟花。

#### Composition

先决定页面骨架，再决定组件。

可选骨架：
- Editorial stack：大标题 + 窄正文 + 强图像。
- Product proof：产品截图先露出，文案围绕真实界面。
- Command center：左导航 + 密集表格/图表 + 右侧详情。
- Conversion path：首屏承诺 + 证据 + CTA + 风险解除。
- Comparison grid：定价、套餐、功能差异，优先可扫读。

避免：
- 所有内容居中。
- 卡片套卡片。
- 每个 section 都像独立海报。
- 只有图标和短句，没有真实产品、数据、案例或状态。

#### Background & Material

背景要有理由。不要为了“高级感”加装饰。

优先：
- 真实产品截图、真实场景图、可检查的物件图。
- 细网格、纸张纹理、轻噪点、工程图线、数据轨迹等与产品有关的材料。
- 大块留白或安静底色，用排版撑质感。

少用：
- 抽象渐变球、模糊光斑、无意义 bokeh。
- 暗色背景上堆发光边框。
- Stock photo 当主视觉但看不清产品。

#### Motion

动效少而准：
- 首屏加载可做一次层级进入。
- Hover 要表达状态，不要只放大。
- Dashboard 和工具页动效要短，避免影响重复操作。
- Landing page 可用 scroll reveal，但不能遮住信息。

#### Components

组件要像可用产品：
- 按钮有明确主次、hover、focus、disabled。
- 表单有错误态、帮助文本、输入约束。
- 卡片只用于重复项目、modal、工具面板，不用来包整段页面。
- Pricing / dashboard / docs 要优先信息密度和可扫读性。

## 输出格式

### 只做设计方向

```markdown
方向：[一句话，不超过 28 字]

为什么这样做：
[产品、用户、页面目标对应的判断]

视觉系统：
- 字体：[选择 + 用法]
- 色彩：[主背景、文字、动作色、状态色]
- 版式：[页面骨架、密度、首屏处理]
- 材质/图片：[用什么真实资产或纹理]
- 动效：[只写必要动效]

反 AI 味处理：
- 删掉/避开：[具体默认套路]
- 保留克制：[哪些地方不做花]
```

### 输出 Design Tokens

```markdown
## Design Tokens

| Role | Value | Use |
| --- | --- | --- |
| Background | #hex | 页面底色 |
| Surface | #hex | 面板/卡片 |
| Text | #hex | 主文字 |
| Muted | #hex | 次级文字/边框 |
| Action | #hex | 主按钮/链接 |
| Accent | #hex | 少量强调 |

Typography:
- Display: [font, weight, size logic]
- Body: [font, weight, line-height]
- Mono: [font, usage]

Shape:
- Radius: [px rule]
- Border: [rule]
- Shadow: [rule]

Spacing:
- Base: [px]
- Section: [desktop/mobile]
- Component gaps: [rule]
```

### 生成 Stitch Prompt

用户明确要设计稿时，用 Stitch。先找或创建项目，再生成 screen。

Prompt 写法：

```markdown
Create a [page type] for [product].

Design direction:
[clear aesthetic stance]

Audience and job:
[who uses it and what they need to do]

Visual system:
- Typography: [fonts and hierarchy]
- Palette: [roles, not just colors]
- Layout: [composition skeleton]
- Background/material: [specific treatment]
- Components: [states and density]
- Motion suggestion: [only if relevant]

Content structure:
1. [section]
2. [section]
3. [section]

Avoid:
- Inter/Roboto/system-font default SaaS look
- purple-blue gradient hero
- generic centered hero with floating cards
- card-inside-card layout
- decorative blobs/orbs/bokeh
- icon grid without proof
```

### 做可运行前端

如果用户要页面、组件、artifact 或 Web app：
- 优先遵守现有项目技术栈和组件库。
- 复杂 artifact 可使用 `web-artifacts-builder` 的 React + TypeScript + Tailwind + shadcn 路线。
- shadcn 只当基础零件，不要让默认 shadcn 外观决定最终审美。
- 实现后检查桌面和移动端，确认文本不溢出、组件不重叠、图片和 canvas 不空白。

## 快速禁区

看到这些要主动改：
- Inter / Roboto / Open Sans / Arial 作为无理由默认字体。
- 白底紫蓝渐变 Hero。
- 大标题居中 + 副标题居中 + 两个按钮 + 三列卡片。
- 满屏圆角卡片，所有圆角都是 16/24/32px。
- 假产品截图、看不清的 stock 图、无业务含义的 3D 插画。
- 所有 section 都是“标题 + 描述 + 卡片网格”。
- 颜色只有一个色相的深浅变化。
- 文案解释 UI 怎么用，而不是让 UI 自己可理解。

## 交付前自检

交付前默查，不要把过程输出给用户：

1. 这套设计去掉品牌名后，会不会像任何 SaaS 模板？
2. 第一屏有没有真实产品、真实场景、真实数据或明确视觉记忆点？
3. 字体选择是否有理由，是否避开无意识默认值？
4. 色彩是否服务信息和动作，而不是装饰？
5. 页面骨架是否适合任务，还是套了通用 landing 模板？
6. 移动端是否还能读，按钮文字是否会挤爆？
7. 有没有卡片套卡片、装饰光斑、抽象渐变这些偷懒痕迹？

有任意 2 条不通过，重做视觉方向或首屏。
