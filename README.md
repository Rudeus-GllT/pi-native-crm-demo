# Pi Native CRM · 交互演示站

**入口（直达演示）**：<https://rudeus-gllt.github.io/pi-native-crm-demo/>

打开后立刻进入会话收件箱；直接可用的深链接：

| 页面 | 链接 |
| --- | --- |
| 会话收件箱 | <https://rudeus-gllt.github.io/pi-native-crm-demo/app/#/app/inbox> |
| 客户与线索 | <https://rudeus-gllt.github.io/pi-native-crm-demo/app/#/app/contacts> |
| Agent-CRM 工作台 | <https://rudeus-gllt.github.io/pi-native-crm-demo/app/#/app/ai/workbench> |
| 待人工拍板 | <https://rudeus-gllt.github.io/pi-native-crm-demo/app/#/app/ai/approvals> |

## 结构

```
/
├─ index.html        仅一个跳转：/ → ./app/#/app/inbox（没有介绍页）
├─ app/              完整的 CRM 交互演示，来源 https://crm.helson.top/
│  ├─ index.html     SPA 壳（hash 路由）
│  ├─ views.js / app.js / welcome.js / data.js / followups-state.js
│  ├─ styles.css / followups/*.css / about.html / mobile.html
│  ├─ avatars/*.jpg
│  └─ followups/     会话跟进模块（含 2.2 MB 的打包文件）
├─ serve.mjs         本地预览服务器（线上不需要）
└─ .nojekyll         GitHub Pages 不做 Jekyll 处理
```

约 2.8 MB，纯静态，无构建步骤、无外部 CDN。

## 本地预览

```powershell
node serve.mjs 4311
# http://127.0.0.1:4311/  → 自动进入演示
```

## 部署方式

GitHub Pages，分支 `main`、根目录 `/`，文件由 Git Data API 写入（本机 `git push` 走
`.gitconfig` 里的本地代理，代理没开时推不上去，API 写入绕开了这一层）。

改单个文件：

```powershell
$b64 = [Convert]::ToBase64String([IO.File]::ReadAllBytes('app/index.html'))
gh api -X PUT repos/Rudeus-GllT/pi-native-crm-demo/contents/app/index.html `
  -f message="update" -f content=$b64 -f sha="$(gh api repos/Rudeus-GllT/pi-native-crm-demo/contents/app/index.html --jq .sha)"
```

整体替换：clone 下来正常提交（需要能连 github.com，必要时先开代理）。

## 换到 Cloudflare Pages（可选）

```powershell
npx wrangler pages deploy . --project-name pi-native-crm-demo --branch main
```

或网页 **Workers & Pages → Create → Pages → Upload assets** 拖入本文件夹。

## 边界

- 纯静态前端：不启动 Next.js、Supabase、worker 或任何模型，没有后端可被调用。
- 顶栏自带声明：「纯净态交互演示 · 虚构业务数据与受控 AI 模拟，所有操作仅保存在本地浏览器，无真实外发」。
- 数据全部虚构；外发审批护栏默认开启；点「重置数据」回到初始状态。

## 版权

`app/` 来自 <https://crm.helson.top/>（Pi Native CRM 项目的演示站），更上游源码是
[helsome/AiNativeCrm](https://github.com/helsome/AiNativeCrm)（MIT）。本仓库只是它的静态部署。
