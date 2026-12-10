# 作品站：Pi Native CRM 演示入口

给「作品链接」用的静态站点，**上传即上线**：没有构建步骤、没有外部 CDN、没有后端请求，
整站 650 KB 左右。

```
portfolio-site/
├─ index.html            作品首页（项目介绍 + 架构 + 边界说明）
├─ demo/                 在线交互演示（复制自 AiNativeCrm-main/examples/chat-first-demo/dist）
├─ assets/
│  ├─ workbench-preview.jpg   工作台设计稿（docs/design 原图压缩）
│  └─ demo-workbench.jpg      演示第一屏的真实截图
├─ serve.mjs             本地预览服务器（线上不需要）
└─ .nojekyll             让 GitHub Pages 不做 Jekyll 处理
```

上层目录还有 `pi-native-crm-site.zip`（34 万字节），是**只含上线产物**的压缩包
（`index.html` + `assets/` + `demo/`），专门用来拖拽上传。

## 本地预览

```powershell
node portfolio-site/serve.mjs 4311
# 首页     http://127.0.0.1:4311/
# 在线演示 http://127.0.0.1:4311/demo/#/app/ai/workbench
```

（`AiNativeCrm-main` 自带的 `node scripts/serve-agent-demo.mjs` 服务的是同一份演示构建，端口 3008。）

---

## 方案 A：Cloudflare Pages（当前选择）

### A1. 网页拖拽上传（最快，不需要装任何东西）

1. 打开 <https://dash.cloudflare.com/>，登录后进入 **Workers & Pages**。
2. **Create** → **Pages** → **Upload assets**。
3. 项目名填 `pi-native-crm-demo`（这个名字决定域名，全球唯一；被占用就加后缀，如 `pi-native-crm-demo-cn`）。
4. 把 **`portfolio-site` 文件夹**整个拖进去（或者拖 `pi-native-crm-site.zip`）。
5. **Deploy**。等 10–30 秒，你会拿到：

```
https://pi-native-crm-demo.pages.dev/
```

演示深链接（放进简历/作品集就用这个）：

```
https://pi-native-crm-demo.pages.dev/demo/#/app/ai/workbench
```

> 拖拽时注意：要传的是**文件夹里的内容**（`index.html` 在根目录）。上传目录里如果 `index.html`
> 在子目录，首页会 404。

### A2. 命令行直传（以后更新内容更快）

```powershell
# 第一次：登录（会弹出浏览器授权，一次就够）
npx wrangler login

# 之后每次更新
npx wrangler pages deploy portfolio-site --project-name pi-native-crm-demo --branch main
```

也可以不走交互登录，改用 API Token（Cloudflare Dashboard → My Profile → API Tokens →
Create Token → 模板 **Edit Cloudflare Workers**）：

```powershell
$env:CLOUDFLARE_API_TOKEN = "<你的 token>"
$env:CLOUDFLARE_ACCOUNT_ID = "<你的 account id>"
npx wrangler pages deploy portfolio-site --project-name pi-native-crm-demo --branch main
```

### A3. 自定义域名（可选，最像作品集的形态）

Pages 项目 → **Custom domains** → 添加你的域名 → 按提示加一条 CNAME（`xxx.pages.dev`）。
Cloudflare 会免费签证书，几十秒生效。

## 方案 B：GitHub Pages（备选）

本机已登录 `gh`，随时可以：

```powershell
cd portfolio-site
git init -b main && git add -A && git commit -m "chore: portfolio site"
gh repo create <仓库名> --public --source=. --remote=origin --push
gh api -X POST repos/<你的用户名>/<仓库名>/pages -f "source[branch]=main" -f "source[path]=/"
# → https://<你的用户名>.github.io/<仓库名>/
```

> 注意：`github.com` 的 HTTPS 访问在本机走的是 `.gitconfig` 里配置的本地代理
> （`http.https://github.com.proxy=http://127.0.0.1:7890`）。那个代理没开时 `git push` 会失败，
> 需要先启动代理，或临时绕开：`git -c http.https://github.com.proxy= push`。

## 方案 C：Netlify Drop

<https://app.netlify.com/drop> 拖入 `portfolio-site` 文件夹，立刻得到 `https://<随机名>.netlify.app`，
登录后可改名、绑域名。零配置。

## 国内访问的现实情况

- `*.pages.dev`、`*.github.io`、`*.netlify.app` 在国内的连通性都不算稳，微信/飞书里点开偶尔要等几秒。
- 如果投递对象主要在国内，稳的做法是 **对象存储静态托管 + 已备案域名**（腾讯云 COS / 阿里云 OSS
  的「静态网站」功能）。站点纯静态、无外部依赖，换托管只是把文件夹拷过去。
- 只做作品展示的话，Cloudflare Pages + 自定义域名通常够用。

## 更新演示内容（源码改了以后）

```powershell
# 1) 如果改了 examples/chat-first-demo，先重新构建那份演示
# 2) 覆盖到作品站
Remove-Item portfolio-site/demo/* -Recurse -Force
Copy-Item AiNativeCrm-main/examples/chat-first-demo/dist/* portfolio-site/demo -Recurse -Force
# 3) 重新打包/上传
```

## 注意事项

- **只放静态产物。** 不要把 `.env*`、Supabase key、模型凭据混进这个文件夹；演示本身不读任何配置。
- **版权**：演示内容来自 MIT 许可的 [helsome/AiNativeCrm](https://github.com/helsome/AiNativeCrm)，页脚已注明来源与许可。
  如果是团队项目，请在首页补一段真实分工（负责模块 / commit 范围 / 可核验证据），不要替团队领功。
- 演示数据全部虚构，页面不发起模型或第三方请求，可以放心公开。
