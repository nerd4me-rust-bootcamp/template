# Geektime Rust 语言训练营

## 环境设置

### 安装 Rust

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

### 安装 VSCode 插件

- Dependi: Rust 及多语言包依赖管理（替代已归档废弃的 `crates` 插件）
- Tombi: TOML 语言支持与格式化（替代长期维护停滞的 `Even Better TOML`）
- Better Comments: 优化注释显示
- Error Lens: 错误提示优化
- GitLens: Git 增强
- GitHub Copilot: 代码提示
- indent-rainbow: 缩进显示优化
- Prettier - Code formatter: 代码格式化
- REST Client: REST API 调试
- rust-analyzer: Rust 语言支持（已原生内置 Test Explorer 与测试 CodeLens，无需再装第三方测试插件）
- Todo Tree: TODO 高亮与汇总（替代已停更的 `TODO Highlight`）
- vscode-icons: 图标优化
- YAML: YAML 文件支持

### 安装 cargo-binstall（可选，推荐）

`cargo-binstall` 可以直接下载预编译二进制文件，大幅缩短后续 Cargo CLI 工具的安装时间：

```bash
cargo install --locked cargo-binstall
```

安装后可将下文中的 `cargo install --locked <tool>` 替换为 `cargo binstall <tool>`。

### 安装 cargo generate

cargo generate 是一个用于生成项目模板的工具。它可以使用已有的 github repo 作为模版生成新的项目。

```bash
cargo install --locked cargo-generate
```

在我们的课程中，新的项目会使用 `tyr-rust-bootcamp/template` 模版生成基本的代码：

```bash
cargo generate tyr-rust-bootcamp/template
```

### 安装 pre-commit

pre-commit 是一个代码检查工具，可以在提交代码前进行代码检查。

```bash
uv tool install pre-commit
uv tool upgrade pre-commit --no-cache
```

安装成功后运行 `pre-commit install` 即可。

### 安装 Cargo deny

Cargo deny 是一个 Cargo 插件，可以用于检查依赖的安全性与许可证合规性。

```bash
cargo install --locked cargo-deny
```

首次配合 pre-commit 的 `--offline` 模式使用前，需先联网拉取一次本地漏洞数据库：

```bash
cargo deny fetch
```

### 安装 typos

typos 是一个拼写检查工具。

```bash
cargo install --locked typos-cli
```

### 安装 git cliff

git cliff 是一个生成 changelog 的工具。

```bash
cargo install --locked git-cliff
```

### 安装 cargo nextest

cargo nextest 是一个 Rust 增强测试工具。

```bash
cargo install --locked cargo-nextest
```
