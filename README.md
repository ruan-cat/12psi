# erp-web

## 格式化

- `pnpm format`：先执行 `rumdl fmt --no-cache .`（仅 MD089 中英数字间距），再执行 `oxfmt --write .`。
- 配置文件：根目录 `.oxfmtrc.json`、`.rumdl.toml`。
- 提交前由 lint-staged 格式化暂存文件；工作区保存使用 Oxc 与 rumdl。
