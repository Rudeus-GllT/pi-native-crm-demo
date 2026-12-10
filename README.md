# Pi Native CRM · 作品演示站

线上地址（GitHub Pages，HTTPS）：

| 页面 | 链接 |
| --- | --- |
| 作品首页（项目介绍 / 架构 / 边界说明） | <https://rudeus-gllt.github.io/pi-native-crm-demo/> |
| 在线交互演示（建议入口） | <https://rudeus-gllt.github.io/pi-native-crm-demo/demo/#/app/ai/workbench> |
| 演示另一起点（联系人） | <https://rudeus-gllt.github.io/pi-native-crm-demo/demo/#/app/contacts> |

## 这是什么

一个**纯静态**的作品演示站，用来把 [Pi Native CRM](https://github.com/helsome/AiNativeCrm)（MIT）
这个 Agent 原生 CRM 工作台直接跑在浏览器里给人看：

- `index.html` — 作品首页：一句话定位、执行时间线截图、六项能力、系统设计架构图、演示边界说明
- `demo/` — 项目内置的独立静态演示（`examples/chat-first-demo/dist`），62 条界面路由、虚构数据，
  不需要后端、不需要登录、不发起任何模型或第三方请求
- `assets/` — 工作台设计稿、演示第一屏真实截图，以及 `architecture.svg`：系统设计架构图
  （从演示站的「架构导览」里抽出的矢量图，10 KB，缩放不糊）

整站 650 KB，无构建步骤、无外部 CDN，任何静态托管都能直接放。

## 本地预览

```powershell
node serve.mjs 4311
# 首页     http://127.0.0.1:4311/
# 在线演示 http://127.0.0.1:4311/demo/#/app/ai/workbench
```

## 它现在怎么部署的

GitHub Pages，分支 `main`、根目录 `/`，文件由 Git Data API 写入（本机 `git push` 走的是
`.gitconfig` 里的本地代理，代理没开时推不上去，API 写入绕开了这一层）。

更新内容时二选一：

```powershell
# 方式 1：gh api 覆盖单个文件（适合改 index.html）
$b64 = [Convert]::ToBase64String([IO.File]::ReadAllBytes('index.html'))
gh api -X PUT repos/Rudeus-GllT/pi-native-crm-demo/contents/index.html `
  -f message="update index" -f content=$b64 -f sha="$(gh api repos/Rudeus-GllT/pi-native-crm-demo/contents/index.html --jq .sha)"

# 方式 2：clone 下来正常提交（需要能连 github.com，必要时先开代理）
git clone https://github.com/Rudeus-GllT/pi-native-crm-demo.git
```

## 换到 Cloudflare Pages（可选）

同一份文件夹直接可用：

```powershell
npx wrangler pages deploy . --project-name pi-native-crm-demo --branch main
# → https://pi-native-crm-demo.pages.dev/
```

或者网页 **Workers & Pages → Create → Pages → Upload assets**，把本文件夹拖进去。

> 国内访问 `*.pages.dev` 通常比 `*.github.io` 稳一些；两者都不算快时，稳的做法是
> 对象存储静态托管 + 已备案域名（腾讯云 COS / 阿里云 OSS 的「静态网站」功能），
> 把本文件夹拷过去即可。

## 边界（写清楚，别人来核对）

- 演示是**静态构建**：不启动 Next.js、Supabase、worker 或任何模型，没有后端可被调用。
- 数据**全部虚构**；「真实模型录制」是只读回放，不证明 Mem0 / WeKnora / Langfuse 已连通。
- 实验室进度只存在浏览器 `localStorage`，不是服务端持久化。
- 真实产品是自托管的 Next.js + Supabase 应用，租户隔离、审批、审计、预算等能力在服务端实现。

## 版权

演示内容来自 [helsome/AiNativeCrm](https://github.com/helsome/AiNativeCrm)，MIT 许可；
本仓库只是它的静态部署与一页说明，产品代码版权归原作者。
