# openai/mcpfs

## 简介

OpenAI 开源的 Rust 小工具：把一个或多个 MCP 服务器挂载成只读文件系统（Linux FUSE，或经 virtio-fs 提供给虚拟机），资源和 Skill 文件可用 `ls`、`cat` 直接读，每个 MCP 工具变成一条可带 `--help` 的 shell 命令。

## 适用场景

- 适合：想理解 MCP「资源 / 工具 / Skill」到底长什么样，用最熟悉的 Unix 命令逐个查看；让只会跑 shell 的 Agent 或沙箱虚拟机用上 MCP 工具；给学生演示「工具调用 = 带参数的命令」。
- 不适合：生产环境（README 明确是开发者 demo，不建议生产使用）；Windows / macOS 本机（需要 Linux FUSE 3）；挂载不信任的 MCP 服务器。

## 快速用法

对照上游 README「Build」「Mount with FUSE」（2026-12-09，main）：

```bash
cargo build --workspace --locked --release
mkdir -p /tmp/openai-docs
target/release/mcpfs-fusefs mount https://developers.openai.com/mcp /tmp/openai-docs
# 另开终端
ls /tmp/openai-docs/tools
/tmp/openai-docs/tools/search_openai_docs --pretty --query 'Responses API streaming' --limit=1
fusermount3 -u -- /tmp/openai-docs
```

仓库自带单服务器演示 `./examples/fuse-single/run.sh`（脚本已核对存在，未实际运行）。

## 推荐理由

MCP 的教程多从 SDK 讲起，mcpfs 换了个角度：把协议对象映射成目录和可执行文件，「一切皆文件」地看清一个 MCP 服务器暴露了什么，也提供了让无 MCP 客户端的环境复用工具的思路。和已收录的 `Power-Agent/PowerMCP`（电力软件 MCP 服务器）搭配，可以把电力工具挂成命令来演示。2026-12-01 创建，入库时约 3,400 Star，属于近期 Star 激增；Apache-2.0。官方标注 demo 性质，默认分支目前仅一次提交。

## 入库日期

2026-12-09

## 源链接

https://github.com/openai/mcpfs

## 是否已 Star

是（2026-12-09，每周策展自动化代为点亮）。
