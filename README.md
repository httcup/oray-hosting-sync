# oray-hosting-sync

每 15 分钟检查一次（错峰分钟 :07/:22/:37/:52，避开整点拥堵）下面两个仓库的最新提交，发现变化就把 GitHub 打包的 zip 通过 `hsk-cli file-hosting update` 覆盖到对应的花生壳网站托管资源（资源 ID、访问地址、绑定域名、访问口令都保持不变）。

| 站点 | GitHub 仓库 | 分支 | 花生壳资源 | 资源 ID | 访问地址 |
| --- | --- | --- | --- | --- | --- |
| 书签收藏 | `httcup/httcup.github.io` | `gh-pages` | `httcup.github.io-gh-pages.zip` | `1798514301511007127` | https://gicp.fun/s/o6gb96 · https://hhhhhh.gicp.fun |
| 小胡小胡博客 | `httcup/blog` | `main` | `blog-main.zip` | `1798514790691116946` | https://gicp.fun/s/pvjp58 · https://xhxhxh.gicp.fun |
| 投稿/留言页 | `httcup/support` | `main` | `support-main.zip` | `1798526211756314974` | https://gicp.fun/s/s7d1x4 · https://ffffff.gicp.fun |

## 工作原理

`.github/workflows/sync-oray.yml`：

1. `git ls-remote` 取上游分支最新 commit SHA；
2. 用 `actions/cache` 以 SHA 为 key 判断这次提交是否已经同步过，命中则跳过（不下载、不上传）；
3. 未命中时：下载 `https://github.com/<repo>/archive/refs/heads/<branch>.zip` → 安装 `@aweray/hsk-cli` → 写入 API Key → `hsk-cli file-hosting update <zip> --resource-id <id> --yes --json`；
4. 成功后保存该 SHA 的缓存标记。

## 需要配置的 Secret

- `HSK_API_KEY`：花生壳任务级 API Key（`ph_key_...`，`hsk-cli enroll --scene all` 签发），写在仓库 Settings → Secrets and variables → Actions。

## 手动操作

- 手动触发：Actions → Sync to Oray hosting → Run workflow。
- 更换资源：改 `sync-oray.yml` 里 `matrix.site` 的 `repo / branch / resource_id / zip` 四项。
- 本机登录与查资源：`hsk-cli auth login`、`hsk-cli file-hosting list --json`。
