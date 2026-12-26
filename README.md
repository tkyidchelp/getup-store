# Get Up 软件商店 · 数据仓库

- `data/index.json`：全站索引（各应用摘要，供商店列表/搜索/榜单使用）
- `data/apps/<应用ID>.json`：单个应用清单（版本、安装包地址、介绍、截图等）
- 安装包本体存放在本仓库的 **Releases**，tag 约定 `<应用ID>-v<版本>`

写入方式（二选一）：
1. 管理端 https://getup.543890.xyz/admin 上传（经 Cloudflare Worker 转存，推荐）
2. `node scripts/publish.mjs --app <id> --version <v> --file <path> --worker https://getup.543890.xyz --token <ADMIN_TOKEN>`
