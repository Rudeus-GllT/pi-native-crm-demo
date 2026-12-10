# Pi Native CRM · 作品演示站

线上地址（GitHub Pages，HTTPS）：

| 页面 | 链接 |
| --- | --- |
| 作品首页（介绍 / 架构图 / 边界说明） | <https://rudeus-gllt.github.io/pi-native-crm-demo/> |
| 完整交互演示（会话收件箱，**建议入口**） | <https://rudeus-gllt.github.io/pi-native-crm-demo/app/#/app/inbox> |
| 客户与线索 | <https://rudeus-gllt.github.io/pi-native-crm-demo/app/#/app/contacts> |
| Agent-CRM 工作台 | <https://rudeus-gllt.github.io/pi-native-crm-demo/app/#/app/ai/workbench> |

## 这是什么

一个**纯静态**的 CRM 作品演示站：

- `index.html` — 作品首页：定位、真实界面截图、六项能力、系统设计架构图（矢量）、演示边界说明
- `app/` — **完整的 CRM 交互演示**（会话收件箱、客户与线索、销售漏斗、停滞风险雷达、日程预约、
  Agent-CRM 工作台、跟进流程、客户记忆与规则、本体论与评测、跟进任务、回复模板库、指标分析、工作区设置、
  架构导览、手机端）：所有操作只存在浏览器，纯静态、无真实外发。来源：<https://crm.helson.top/>
- `assets/` — 三张真实界面截图（收件箱 / 工作台 / 客户与线索）+ `architecture.svg`（系统设计架构图，10 KB 矢量）

整站约 3 MB，无构建步骤、无外部 CDN，任何静态托管都能直接放。

## 本地预览

```powershell
node serve.mjs 4311
# 首页     http://127.0.0.1:4311/
# 演示     http://127.0.0.1:4311/app/#/app/inbox
```

## 它现在怎么部署的

GitHub Pages，分支 `main`、根目录 `/`，文件由 Git Data API 写入（本机 `git push` 走的是
`.gitconfig` 里的本地代理，代理没开时推不上去，API 写入绕开了这一层）。

更新内容时二选一：

```powershell
# 方式 1：gh api 覆盖单个文件（适合改 index.html / 换截图）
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

- 演示是**纯静态前端**：不启动 Next.js、Supabase、worker 或任何模型，没有后端可被调用。
- 界面顶栏自己写着：「纯净态交互演示 · 虚构业务数据与受控 AI 模拟，所有操作仅保存在本地浏览器，无真实外发」。
- 数据**全部虚构**；外发审批护栏默认开启，所有对客动作停在提案阶段。
- 真实产品是自托管的 Next.js + Supabase 应用：RLS 租户隔离、审批、审计、预算在服务端实现。

## 版权

- 演示应用（`app/`）来自 <https://crm.helson.top/>，即 Pi Native CRM 项目的演示站；
  更上游的源码是 [helsome/AiNativeCrm](https://github.com/helsome/AiNativeCrm)（MIT）。
- 本仓库只做它在 GitHub Pages 上的静态部署，外加一页介绍。
