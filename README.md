# 2026 国内 ChatGPT Plus / Pro 订阅、Codex CLI 0.174 配额核对与高校企业国内开票指南

[![在线静态图文版](https://img.shields.io/badge/在线图文指南-GitHub_Pages-059669?style=for-the-badge)](https://siuserxiaowei.github.io/chatgpt-plus-pro-guide-2026/)
[![官网入口](https://img.shields.io/badge/PayForGPT-官网直达-10b981?style=for-the-badge)](https://payforgpt.com/)
[![开票核对日期](https://img.shields.io/badge/Last_Verified-2026--12--19-0f172a?style=for-the-badge)](#5-高校课题组与企业国内开票报销清单)

> **面向人群**：中国大陆开发者、科研与高校师生、港澳（HK/MO）ChatGPT/Codex 用户，以及需要**国内数电普票或增值税专票报销**的企业研发团队。<br>
> **在线阅读与一键复制工具版**：[https://siuserxiaowei.github.io/chatgpt-plus-pro-guide-2026/](https://siuserxiaowei.github.io/chatgpt-plus-pro-guide-2026/)

---

## 目录

1. [2026 年 12 月 ChatGPT 全档位对比（Go / Plus / Pro 100 / Pro 200 / Pro 500）](#1-2026-年-12-月-chatgpt-全档位对比)
2. [国内免海外信用卡订阅流程（支付宝 · 免账号密码）](#2-国内免海外信用卡订阅流程)
3. [Codex CLI `v0.174.0` `/status` 配额核对与 `config.toml` 速查](#3-codex-cli-v01740-配额核对与-configtoml-速查)
4. [2026-12-11 Custom GPTs 迁移 Plugins 核对清单](#4-2026-12-11-custom-gpts-迁移-plugins-核对清单)
5. [高校课题组与企业国内开票报销清单](#5-高校课题组与企业国内开票报销清单)
6. [港澳用户（HK/MO）特别说明与免费自检工具](#6-港澳用户特别说明与免费自检工具)
7. [高频问题 FAQ](#7-高频问题-faq)

---

## 1. 2026 年 12 月 ChatGPT 全档位对比

2026 年底 OpenAI 的个人与高频编程订阅档位已细分为 5 档。下单前建议结合自身日常对话频次、Codex CLI 并发强度与报销需求选择对应档位（价格与在售规格以 [ChatGPT 充值与代充（PayForGPT 官网）](https://payforgpt.com/) 实时页面为准）：

| 套餐档位 | 参考月价（RMB） | 开通方式 | Codex / 推理配额特征 | 适合人群 |
| :--- | :---: | :--- | :--- | :--- |
| **ChatGPT Go** | ¥80 / 月 | 官网自助下单 | 基础付费配额，轻量日常问答与写作 | 轻度个人用户、学生入门体验 |
| **ChatGPT Plus** | ¥160 / 月 | 官网自助下单 | 标准主力配额，覆盖主力对话、文件分析与基础 Codex 需求 | 绝大多数个人用户、日常办公与开发 |
| **ChatGPT Pro 100 (5x)** | ¥849 / 月 | 官网自助下单 | 约为 Plus 5 倍高频配额，面向重度研发与多任务并发 | 独立开发者、高频使用 Codex CLI 的工程师 |
| **ChatGPT Pro 200 (20x)** | ¥1499 / 月 | 官网自助下单 | 约为 Plus 20 倍高并发配额，长上下文与深度推理主力 | 重度 AI 研发、Agent 编排与高强度生产场景 |
| **ChatGPT Pro 500** | 专属报价 | [一对一咨询开通](https://payforgpt.com/chatgpt-pro-500-guide) | 超高频定制档位，需结合团队并发需求评估 | 实验室、工作室及极高频多终端用户 |

> **重要边界说明**：
> - **不单独出售 Codex Credits（无独立积分包）**：所有 Codex 配额均随对应官方 ChatGPT 订阅档位生效。
> - **无需提供账号密码**：[PayForGPT](https://payforgpt.com/) 支持支付宝结算与人工核单转账，**付款后加客服微信，一对一指导开通，不需要提供账号密码**（亦可在工作台通过一次性临时 Session JSON 引导完成，不收集也不保存 OpenAI 登录密码）。
> - **透明售后规则**：**充值失败，全额退款**；订阅周期内（30 天内）如因非账号自身原因出现掉订阅情况，免费补开一次，若无法补开则按剩余天数退款。

---

## 2. 国内免海外信用卡订阅流程

如果手头没有支持境外扣款的 Visa/Mastercard 信用卡，或遇到 App Store 礼品卡风控、虚拟卡拒付，可按以下 4 步完成正规开通：

1. **下单前先做账号环境自检（免费）**  
   打开 [PayForGPT 账号开通前自检工具](https://payforgpt.com/tools/account-precheck)，核对当前账号所在区域、历史订阅状态、是否残留旧 iOS/Google Play 自动续费冲突，避免重复扣费或风控报错。
2. **选择档位并免密登录下单**  
   访问 [https://payforgpt.com/](https://payforgpt.com/)，按需选择 `Go / Plus / Pro 100 (5x) / Pro 200 (20x)`，使用 Google 一键登录或邮箱 6 位验证码登录创建订单（创建订单本身不扣款）。
3. **完成付款并核对订单**  
   个人自用可按结算页指引支付，人工转账请联系微信 siuserxiaowei（小伟） 并备注订单号。单位或学校报销请先按[开票清单](#5-高校课题组与企业国内开票报销清单)确认含票报价与付款账户，再付款。
4. **免密码开通与验收**  
   **付款后加客服微信，一对一指导开通，不需要提供账号密码**。开通后刷新 ChatGPT 官网页面核对当前套餐与到期时间；如需立即失效本次临时会话，可在 ChatGPT `Settings → Security` 中点击 `Log out of all devices`。

---

## 3. Codex CLI `v0.174.0` 配额核对与 `config.toml` 速查

对于使用 OpenAI Codex CLI（`v0.174.0` 及以上）的开发者，最常遇到的问题是**5 小时滚动窗口**与**周配额重置时间**不清晰，以及多终端下配置漂移。

### 3.1 快速检查版本与实时配额

```bash
# 1. 确认 Codex CLI 版本
codex --version
# 预期输出类似: codex-cli 0.174.0

# 2. 进入交互会话后输入斜杠命令查看账号档位与剩余窗口
/status
```

> 如果想直观换算北京时间（UTC+8）下一次配额重置窗口，可直接使用免费工具：[PayForGPT 配额重置追踪器（Quota Reset Tracker）](https://payforgpt.com/tools/quota-reset-tracker)。

### 3.2 推荐的 `~/.codex/config.toml` 基线模板

```toml
# ~/.codex/config.toml — 适用于 Codex CLI v0.174.0+
model = "gpt-5.3-codex"
model_reasoning_effort = "medium"
approval_policy = "on-request"
sandbox_mode = "workspace-write"

# 减少无效大文件上下文消耗，降低触发 5 小时配额上限的概率
project_doc_max_bytes = 32768

[tui]
status_line = ["model-with-reasoning", "context-remaining", "five-hour-limit", "weekly-limit"]

[features]
shell_snapshot = true
```

**配额省流 3 条实用习惯**：
- 日常改单文件、写测试保持 `model_reasoning_effort = "medium"`，仅在复杂架构重构时临时切 `high`。
- 单个长任务拆分为多个短会话，避免单轮上下文膨胀导致 5 小时配额过快耗尽。
- 频繁触顶 Plus 额度时，对比 [配额重置追踪器](https://payforgpt.com/tools/quota-reset-tracker) 统计实际周耗量，再决定升级 `Pro 100 (5x)` 或 `Pro 200 (20x)`。

---

## 4. 2026-12-11 Custom GPTs 迁移 Plugins 核对清单

OpenAI 计划于 **2026 年 12 月 11 日** 推进 Custom GPTs 向新版 Plugins（Apps / Actions 工作流）生态的兼容性调整与迁移过渡。重度依赖自定义 GPT 工作流的个人与团队建议在 12 月 11 日前完成以下核对：

- [ ] **导出全部 System Instructions（系统指令）**：将关键 Custom GPT 的完整 Prompt 与版本记录备份至本地 Markdown / Git 仓库，避免入口变更导致找不到旧配置。
- [ ] **盘点 Knowledge 附件源文档**：确认上传到知识库的 PDF / CSV / JSON 文件本地均有原始副本，检查文件体积与字段编码。
- [ ] **检查 External Actions（OpenAPI Schema）与鉴权**：核对 OAuth Redirect URI、API Key 环境变量及回调域名，确保迁移至 Plugins/Apps 规范后仍可正常通过校验。
- [ ] **验证团队共享权限**：原通过链接共享给同事或课题组的 Custom GPT，提前记录共享成员名单并在新界面重新验证可见范围。
- [ ] **确认订阅档位连续性**：避免在迁移窗口期因海外卡失效导致账号掉回 Free 档位，进而影响高频测试与插件调用。

---

## 5. 高校课题组与企业国内开票报销清单

如需单位抬头，请先向财务确认票种、报销范围及付款方式。个人零售订单付款后无法补开单位或学校抬头。

> **PayForGPT 开票说明（2026-12-19）**
>
> 国内数电普票票面税率 1%，专票票面税率 3%，含票实付金额另行报价（付款前书面确认抬头、类目与开票时间）。

### 5.1 个人 / 课题组报销（数电普通发票）
1. 向财务核对单位全称、纳税人识别号和课题号备注要求，开票类目应与实际购买的服务一致。
2. 付款前查看 [PayForGPT 开票说明与样票](https://payforgpt.com/invoices)，联系微信 siuserxiaowei（小伟），书面确认含票总价及适用的公务卡或对公账户。
3. 按确认的方式付款，保留数电发票原件、订单、付款凭证及验收记录。高校课题组可参阅[实验室采购说明](https://payforgpt.com/lab)。

### 5.2 企业与团队批量采购（5 席起）
1. 团队规模达到 **5 席及以上** 时，可直接通过 [PayForGPT 企业采购专区](https://payforgpt.com/qiye-caigou) 对接专属客户经理。
2. 支持**对公银行账户转账**、签章采购协议/报价单，以及**3% 增值税专用发票**。
3. 支持按月或按季度统一对账与席位增减管理，适合研发部、AI 实验室与跨部门增长团队。

---

## 6. 港澳用户（HK/MO）特别说明与免费自检工具

- **关于 Google Gemini / Antigravity**：香港与澳门地区已获得 Google Gemini 与 Antigravity 官方服务支持，港澳用户可直接使用本地官方渠道体验 Google 系产品。
- **港澳用户核心痛点在 ChatGPT / Codex**：由于 OpenAI 官方对港澳地区访问及本地发卡行仍存在限制，港澳开发者与高校师生可将精力聚焦于 ChatGPT（Go / Plus / Pro 100 / Pro 200）与 Codex CLI 的稳定订阅与合规开票。
- **免费实用工具集（无需登录即可使用）**：
  - 开通前账号状态与风险排查：[账号开通前自检工具 (`account-precheck`)](https://payforgpt.com/tools/account-precheck)
  - 5 小时 / 周配额北京时间换算：[配额重置追踪器 (`quota-reset-tracker`)](https://payforgpt.com/tools/quota-reset-tracker)
  - [开票说明与样票](https://payforgpt.com/invoices)
  - [企业对公采购](https://payforgpt.com/qiye-caigou) · [高校实验室采购](https://payforgpt.com/lab)
  - 独立第三方服务与合规边界：[关于 PayForGPT (`/about`)](https://payforgpt.com/about)
  - 开通前服务边界、临时 Session 处理与售后规则：[PayForGPT 信任与安全说明 (`/trust`)](https://payforgpt.com/trust)
  - Codex 额度与档位选择：[Codex 充值与档位说明 (`/codex`)](https://payforgpt.com/codex)
  - 在售参考价（Go ¥80 / Plus ¥160 / Pro 5x ¥849 / Pro 20x ¥1499，以实时页为准）：[ChatGPT 充值价格表 (`/price`)](https://payforgpt.com/price)
  - 客服与开票微信 siuserxiaowei（小伟）

---

## 7. 高频问题 FAQ

### Q1：开通需要把我的 ChatGPT 账号和密码发给客服吗？
不需要。**付款后加客服微信，一对一指导开通，不需要提供账号密码**。工作台也提供基于一次性临时 Session JSON 的引导步骤，全程不索取、不保存 OpenAI 密码；开通完成后你也可以在 ChatGPT 安全设置里一键退出所有设备会话。

### Q2：如果遇到账号异常无法开通，钱怎么退？
**充值失败，全额退款**。如果在 30 天订阅期内非账号自身违规原因出现掉订阅，支持免费补开一次；若无法补开，则按剩余天数比例退款。

### Q3：怎样确认开票后的实付金额？
国内数电普票票面税率 1%，专票票面税率 3%，含票实付金额另行报价（付款前书面确认抬头、类目与开票时间）。请以[开票专线](https://payforgpt.com/invoices)提供的书面报价为准，不能直接按票面税率给商品标价加价。

### Q4：可以只买 Codex 积分（Codex Credits）不买 ChatGPT 会员吗？
目前不单独出售 Codex Credits。建议根据实际每周代码生成量在 [Codex 充值与 ChatGPT 套餐首页](https://payforgpt.com/) 选择 `Plus`（¥160/月）、`Pro 100 (5x)`（¥849/月）或 `Pro 200 (20x)`（¥1499/月）；超重度需求可通过 [Pro 500 专属咨询页](https://payforgpt.com/chatgpt-pro-500-guide) 一对一评估。


### Q5：注册 OpenAI / Codex / Claude 遇到海外手机号短信验证怎么选实体卡？
不建议使用公共免费接码平台或一次性虚拟号段（极易触发关联风控且后续二次验证无法找回）。若需长期低成本自持海外实体手机号收短信，可参考独立第三方指南站 [getgiffgaff 的 Codex 手机验证排查与选卡说明](https://getgiffgaff.com/guides/codex-phone-verification/)（急用可选 [G2 已开通含余额英国实体卡](https://getgiffgaff.com/shop/giffgaff-g2/)，无外币卡可选 [G0 白卡 + £10 官方充值券套装](https://getgiffgaff.com/shop/giffgaff-g0-voucher-combo/)，并用免费 [保号日历提醒工具](https://getgiffgaff.com/tools/keep-number-reminder/) 设第 5 个月提醒；注：独立第三方说明，任何卡均不承诺 100% 通过平台风控）。

---

*本仓库为开源社区维护的 2026 年中文技术与采购参考手册，在线交互版托管于 [GitHub Pages](https://siuserxiaowei.github.io/chatgpt-plus-pro-guide-2026/)。欢迎提交 Issue 反馈最新 Codex CLI 版本变化或报销流程问题。*
