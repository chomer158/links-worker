# links-worker

鲸语短链的 Cloudflare Worker 前置层，配合 https://github.com/chomer158/links 使用。

- 命中短码 → 302 到目标
- 其它路径 → 透传 GitHub Pages
- 计数 → abacus（cookie 去重）

## 部署

一键：https://deploy.workers.cloudflare.com/?url=https://github.com/chomer158/links-worker

或：

```bash
npx wrangler login
npx wrangler deploy
```
