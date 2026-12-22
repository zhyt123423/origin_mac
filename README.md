# origin_mac

在 macOS（Apple Silicon）上原生打开、**原位编辑保存** OriginLab 项目文件（`.opj` / `.opju`），并方便导出/插入 PowerPoint（PPT）查看。

本项目当前基于开源项目 **`john-athan/exodus` `v0.1.0`**（GPL-3.0-or-later，详见 [UPSTREAM.md](./UPSTREAM.md) 与 [LICENSE](./LICENSE)）进行本地构建与针对性增强。

- **协作规范**：见 [AGENTS.md](./AGENTS.md) ｜ **需求与优先级**：见 [REQUIREMENTS.md](./REQUIREMENTS.md)

## 当前进展
- **分支策略**：`main` 保持基础管理文件，`feat/integrate-exodus` 分支已完成 `exodus` 接入与本机验证。
- **已验证能力（基于真实 2026 `.opju` 文件副本 `CPYUA 4.3683 132`）**：
  - ✅ 原生构建 `Exodus.app`（Rust `1.100.0`，零第三方依赖）
  - ✅ 无改动保存逐字节 100% 一致（并自动生成 `.exodus-backup` 原文件备份）
  - ✅ 8/8 张图表成功导出 PNG / SVG（文字保持可编辑文字）
  - ✅ 原位编辑工作表数值单元格、X 轴范围与 X 轴标题并保存回 `.opju`，重新打开与 `verify`（726 个单元格）0 差异
  - ✅ 已修复并验证：
    - 图中顶部独立标题（如 `XT`：`D5.60`、`I5.61`、`Y5.58`、`M5.59`）完整渲染并与 Origin 原图对齐
    - 散点图绑定列的数据点文字标签（`46 11 11 11` + `Style` 单点显示标志）完整渲染，支持跟随点颜色与自动避让，SVG 导出保留为可编辑文字
  - ⚠️ **实测发现的当前限制（后续重点改进）**：
    - 文本标签列（如 `A5dot60!D`，采用 Origin `codec 04` 字符串集 `_MSER_STRINGS_PSET` 编码）暂不支持原位写回保存，界面会安全拦截提示，避免损坏原文件
    - 从 Excel 粘贴数据快速新建散点图（以及将新建图表直接写回 `.opju` 本体，而非旁边辅助文件）尚待针对性打磨
    - 尚无一键导出可编辑 `.pptx` 或 PPT 内双击回开编辑

## 本地环境与启动方式

### 前置依赖
- macOS 13+（当前验证环境：Apple Silicon `arm64`，macOS `27.2.1`）
- Xcode Command Line Tools（`clang`、`iconutil`）
- Rust `1.100.0`（见 `rust-toolchain.toml`）

### 构建 Mac 应用
```bash
tools/bundle.sh --no-install
```
构建完成后打开应用：
```bash
open target/bundle/Exodus.app
```
（也支持命令行直接批量导图：`target/release/exodus --svg <file.opju> <outdir>` 或 `--png`。）

### 运行检查
```bash
tools/validate.sh
```

## 目录说明
```text
origin/
├── AGENTS.md       # AI 资深工程师协作守则
├── UPSTREAM.md     # 上游 exodus 来源与精简说明
├── LICENSE         # GPL-3.0-or-later 许可证
├── crates/         # Rust 核心源码（12 个模块，零外部依赖）
├── tools/          # 构建、打包与验证脚本
├── web/            # WebAssembly 版资源与 CC BY 4.0 示例文件 example.opju
├── assets/         # 应用图标与启动图
├── docs/           # 技术与格式文档（含 .opju 格式逆向说明 docs/format/opju.md）
└── local_samples/  # 本地测试样本目录（已被 .gitignore 忽略，绝不上传 GitHub）
```

> **安全提醒**：所有真实实验 `.opju` / `.opj` 文件默认被 `.gitignore` 忽略（仅公开示例 `web/example.opju` 例外）。编辑重要文件前建议先保留一份备份。
