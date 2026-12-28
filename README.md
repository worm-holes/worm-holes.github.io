# worm-holes.github.io

worm-holes 组织的 GitHub Pages 仓库，同时存放组织的基础设施工作流（fork 自动同步等）。

## Fork 自动同步（`.github/workflows/sync-upstream.yml`）

定时把 fork [worm-holes/gate](https://github.com/worm-holes/gate) 同步到上游 [hezhanleiok/gate](https://github.com/hezhanleiok/gate) 的最新代码。

### 触发方式

- **定时触发**：每天 UTC 00:00（北京时间 08:00），修改 workflow 里的 `cron` 即可调整时间（cron 为 UTC 时间，格式：分 时 日 月 周）。
- **智能模式**：取消注释 workflow 中的每小时 cron（`0 * * * *`），即可每小时检查一次上游、有更新才同步。GitHub 没有“上游仓库更新”的原生事件，轮询 + SHA 比对是无需上游配合的最接近实时的方案。
- **手动触发**：在 Actions 页面选择本 workflow，点击 **Run workflow**。

### 同步逻辑

1. 拉取上游 `main` 分支，与 fork 当前 `HEAD` 比对 SHA；
2. 无变化直接退出，有变化才继续；
3. 优先 fast-forward，与上游分叉（fork 有自己的提交）时退化为普通 merge；
4. 推回 fork 的 `main` 分支；
5. 最后一步调用 [keep-gh-ci-active-action](https://github.com/worm-holes/keep-gh-ci-active-action)：本仓库超过 58 天无提交时自动补一个空提交，防止 GitHub 停用定时 workflow。

## License

[MIT](LICENSE)
