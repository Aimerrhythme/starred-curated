# wrong-nebula/sculta

## 简介

纯 Rust 编写的轻量级无头 3D 多面体建模引擎（原生约 1.7 MB / WASM 约 0.8 MB），提供 CLI、WASM 与 MCP Server，用声明式管道语言 `Sculta-Pipe` 与语义边/面选择器替代体积庞大的无头 Blender（`bpy`）给 AI Agent 建模。

## 适用场景

- 适合：让编程 Agent（Claude Code / Cursor / Codex）通过 CLI 或 MCP 快速生成参数化 3D 模型、导出 GLB/PNG/SVG 预览图，并在脚本里做空间间隙与尺寸断言（`assert`）。
- 不适合：需要照片级光线追踪渲染、复杂材质节点或角色动画的场景（仍应使用 Blender 或专业三维软件）。

## 快速用法

对照上游 README「Quickstart」（2026-12-23，main；未在本机实测）：

- 零安装 WASM 试用：

```bash
npx -y sculta-3d eval --strict --out flange.glb --render flange.png --draw flange.svg <<'EOF'
flange = box(4, 2, 0.4)
  | mat("brushed_steel", color=(0.55, 0.68, 0.85), metallic=0.9, roughness=0.25)
  | cut(cyl(0.5, 1))
  | cut(cyl(0.25, 1), at=[(-1.4,-0.5,0), (-1.4,0.5,0), (1.4,-0.5,0), (1.4,0.5,0)])
section(flange, 0.0)
EOF
```

- 原生 Rust 构建需 Rust 1.82+：`cargo build --release`；Agent 接入参考仓库 `docs/agent-setup.md`（未核实）。

## 推荐理由

专门针对 AI Agent 写 `bpy` 易出错、Blender 安装包近 1 GB 且冷启动慢的痛点重新设计，用声明式管道和语义选择器大幅降低 Agent 建模失败率（README 中与 Blender 5.3 的速度与通过率对比为作者自报，未复现）。2026 年 12 月初发布，入库时约 36,300 Star，近期 Star 激增且持续高频更新；GPL-3.0。

## 入库日期

2026-12-23

## 源链接

https://github.com/wrong-nebula/sculta

## 是否已 Star

否（2026-12-23，本机 gh CLI 凭据已失效且浏览器未登录 GitHub，待登录后补 Star）。
