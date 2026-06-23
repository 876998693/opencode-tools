# Opencode 命令工具 — 网站部署

## 推荐方案：Cloudflare Pages（免费、安全）

### 安全性说明

Cloudflare Pages 提供以下安全保障：
- **自动 HTTPS/SSL** — 所有流量加密传输
- **DDoS 防护** — Cloudflare 全球网络防护
- **WAF（Web 应用防火墙）** — 拦截恶意请求
- **安全响应头** — 已配置 CSP、HSTS、X-Frame-Options 等（见 `_headers` 文件）
- **纯静态前端** — 无后端服务器，无数据库，无攻击面
- **沙箱隔离** — 每个用户的 localStorage 仅在各自浏览器中，互不干扰

### 部署步骤

#### 方式一：通过 GitHub（推荐）

1. 在 GitHub 新建一个仓库
2. 将本目录所有文件推送到仓库
3. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)
4. 进入 **Workers & Pages** → **Pages** → **连接到 Git**
5. 选择你的 GitHub 仓库，点击 **开始设置**
6. 构建设置保持默认（框架预设选 None），点击 **保存并部署**
7. 部署完成后会生成 `https://你的项目名.pages.dev` 链接

#### 方式二：通过 Wrangler CLI

```bash
# 安装 Wrangler
npm install -g wrangler

# 登录 Cloudflare
wrangler login

# 部署（在 deploy 目录下运行）
wrangler pages deploy . --project-name=opencode-tools
```

### 更新

每次修改本地 HTML 后，推送到 GitHub 仓库，Cloudflare Pages 会自动重新部署。

### 安全性最佳实践

1. **不要**在页面中存储密码、API Key 等敏感信息
2. **不要**修改 CSP 头允许外部脚本加载
3. 定期检查 Cloudflare Dashboard 中的安全事件
4. 所有数据存储在用户本地浏览器，服务端无数据
