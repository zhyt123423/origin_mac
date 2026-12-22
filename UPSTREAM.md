# 上游开源来源说明（UPSTREAM.md）

本项目当前基于开源项目 **`john-athan/exodus`** 进行本地构建与二次开发：

- **上游仓库**：https://github.com/john-athan/exodus
- **引入版本**：`v0.1.0`（commit `b096739`，发布于 2026-12-20）
- **开源协议**：`GPL-3.0-or-later`（见根目录 [LICENSE](./LICENSE)）
- **原始说明文档**：见 [docs/UPSTREAM_README.md](./docs/UPSTREAM_README.md)（含内置示例 `web/example.opju` 的 CC BY 4.0 署名与 OriginLab 商标声明）

## 精简说明
为避免仓库体积过大，引入时省略了不参与构建与测试的静态参考图目录：
- `docs/design/`（约 50 MB）
- `assets/interface/`（约 6.1 MB）

其余核心源码（`crates/`）、构建脚本（`tools/`）、网页端（`web/`）、启动图标（`assets/launch/`、`assets/icon.png`）与技术文档（`docs/*.md`、`docs/format/`）均完整保留。
