# vercel-labs/ui

## 简介

Vercel Labs 开源的「UI SDK」：把键盘导航、焦点、选择、关闭、弹层、拖放以及对应的 ARIA 属性做成可组合的 behavior（`@ui-sdk/core`），再用适配器渲染到 React、Vue、Svelte、Solid 和 Web Components。定位是「让编程 Agent 来写组件」，仓库自带给 Agent 用的 Skill。

## 适用场景

- 适合：让 Claude Code / Codex 之类的 Agent 生成前端交互组件时，希望无障碍和键盘行为由库兜底，而不是每次重新手写；同一套组件要在多个前端框架里复用。
- 不适合：要一套现成好看的组件库直接用（它是 headless 行为层，不管样式）；对 API 稳定性要求高的项目，入库时上游仍标注 beta。

## 快速用法

对照上游 README「Install」（2026-11-18 版本）：

```bash
npm install @ui-sdk/react @ui-sdk/core          # 其他框架把 react 换成 vue / svelte / solid / web
npx skills@latest add vercel-labs/ui --skill ui-sdk   # 给 Agent 装 UI SDK Skill
```

之后用 `definePrimitive` 组合 behavior 定义原语，再用各框架的 `createParts` 渲染；完整示例见 README「Example」和 https://ui-sdk.dev/docs 。

## 推荐理由

多数组件库面向人写代码，这个库明确面向 Agent：行为拆成小块、附 Skill，并把 ARIA 等易错点前置到库里，是「Agent 写前端」这条线上少见的基础设施。2026-10-26 新开源，入库时约 5,600 Star，Apache-2.0，属于近期 Star 激增的一类。

## 入库日期

2026-11-18

## 源链接

https://github.com/vercel-labs/ui

## 是否已 Star

是（2026-11-18，每周策展自动化代为点亮）。
