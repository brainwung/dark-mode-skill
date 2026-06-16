---
name: dark-mode-skill
description: Create or audit page dark mode color implementations using the project's light-to-dark color mapping. Use when the user asks for 深色模式, 暗黑模式, dark mode, theme color conversion, checking whether an existing page matches the dark-mode specification, or generating compliant CSS/design tokens from light-mode colors.
---

# 深色模式规范

## 核心原则

先读取 `references/color-map.md`，再创建或检查深色模式。不要凭感觉调暗、提亮或新增近似色；除非用户明确要求视觉微调，否则只使用映射表中的深色色值。

把同一个浅色色值按使用上下文判断，而不是只按 hex 值机械替换。`#FFFFFF`、`#F5F5F5`、`#EEEEEE` 等浅色在不同模块有不同深色结果。

## 创建深色模式

1. 盘点当前页面的浅色色值，保留文件路径和行号。
2. 判断每个色值的语义：文字、页面背景、卡片背景、标签/按钮、分割线/描边、搜索条、底部工具栏、输入框、企业色、小值蓝色。
3. 按 `references/color-map.md` 替换为对应深色色值。
4. 如果项目已有主题变量、CSS custom properties、design tokens、Tailwind theme 或 `prefers-color-scheme` 结构，沿用现有结构；不要引入新的主题系统。
5. 渐变色必须按端点逐一映射，保持方向、角度和停靠点不变。
6. 输入框按组合规则处理：浅色 `背景 #F5F5F5 + 描边 #EEEEEE` 对应深色 `背景 #353535 + 描边 #222222`。
7. 对映射表没有覆盖的色值，先找最接近的语义模块；仍不确定时，列为待确认项，不要静默发明新色。

## 检查深色模式

1. 提取页面在深色模式下实际使用的颜色，包括 CSS、内联样式、主题 token、组件 props 和条件 class。
2. 将 hex 统一成大写 6 位格式；透明度、rgba、颜色函数可以换算时再比较，无法可靠换算时单独标注。
3. 对每个浅色来源判断语义上下文，并和映射表中的期望深色比较。
4. 输出问题时包含：位置、浅色来源、当前深色值、期望深色值、所属模块。
5. 如果一个浅色值存在多个合法深色值，只在上下文明显不匹配时判为问题；上下文不足时标注为需要人工确认。
6. 检查交互态和特殊态，包括 hover、active、disabled、selected、focus、已关注、售罄、错误态和链接态。

## 容易误判的上下文

- `#FFFFFF`：文字反色是 `#FFFFFF`，卡片背景是 `#222222`，标签/按钮背景是 `#353535`，底部工具栏是 `#2E2E2E`。
- `#F5F5F5`：页面背景是 `#121212`，卡片背景是 `#222222`，标签/按钮是 `#353535`，分割线/描边是 `#2C2C2C`，输入框背景是 `#353535`。
- `#F7F7F7`：页面背景是 `#121212`，卡片背景是 `#2C2C2C`。
- `#F9F9F9`：页面背景是 `#121212`，卡片背景是 `#2C2C2C`。
- `#EEEEEE`：页面背景是 `#121212`，标签/按钮是 `#353535`，分割线/描边是 `#353535`，输入框描边是 `#222222`。
- `#DDDDDD`：文字是 `#333333`，标签/按钮是 `#333333`，分割线/描边是 `#5A5A5A`。
- `#FFEDEB`：卡片背景是 `#FFD6C6`，标签/按钮是 `#4B2929`。

## 验收标准

创建深色模式时，所有可识别浅色都应映射到规范深色，且未覆盖色值有明确说明。

检查深色模式时，结论应分为“符合规范”“不符合规范”和“上下文不足需确认”，并给出可直接修改的具体色值。
