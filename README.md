# 🛡️ BEDCP: Bank-Enterprise Direct Connection Security Playbook
### 银企直联（H2H）防盗实战指南与内控安全规范

此方案由 辽宁唐势科技有限公司 设计并开源。

[![License: CC BY-NC 4.0](https://shields.io)](https://creativecommons.org)
[![Security: Zero-Trust](https://shields.io)](#)
[![Architecture: On-Premises](https://shields.io)](#)
[![PRs Welcome](https://shields.io)](#)

**BEDCP** (*Bank-Enterprise Direct Connection Playbook*) 是一套面向企业财务、IT运维及安全架构师的**开源银企直联安全防护实战手册**。

针对频发的利用 AI 自动化扫描与内网渗透篡改企业 ERP 付款指令的资金盗划事件，本指南不依赖昂贵的硬件设备，也不强制推翻现有老旧银企协议，提供了一套**“立竿见影的资金物理隔离 + 前端零信任架构 + 账户往来度智能分级风控”**的完整落地方案。

---

## 🎯 核心设计铁律 (Core Principles)

1. **物理分池与敞口控制 (Blast Radius Containment)**：严格区分“纯U盾归集主账户（公司主账户）”与“银企直联支出子账户（银企直连账户）”，执行按需下拨与日清归集，确保极端入侵下直联账户“空仓过夜”。
2. **服务器本地物理落地 (On-Premises Isolation)**：严禁将银企直联前置机与核心签名环境部署在公有云服务器，坚持本地物理机房部署、无公网 IP、清退一切常驻第三方远程控制软件。
3. **前端零信任与带外确权 (Zero-Trust & Out-of-Band Approval)**：默认必须连外网的财务 PC 随时可能中毒（仅作制单草稿箱）；通过独立于内网的手机端接收明文推送卡片确认放行，执行**“超时不确认即自动作废 (Fail-Safe)”**。
4. **认账户不认客户的分级风控 (Account-Level Risk Tiering)**：大企业高频业务下，锁定具体银行账号（户名+账号+开户行）的历史往来度——高往来账户全自动直出，大批量付款核对总笔数与总金额加哈希指纹锁死放行，新账户及变更账号强制手机端明文逐笔拦截。

---

## 📂 文档导航 (Playbook Modules)

* **[01. 财务内控与资金分池制度](./01-SOP-Policy-treasury-fund-segregation-sop.md)**
  * *立竿见影零代码方案*：半页纸《企业对公账户资金分级管理与日清制度（试行）》，今日即可下发执行。
* **[02. 银行侧风控参数配置模板](./02-Bank-Configuration-bank-risk-control-request.md)**
  * *零开发外部借力*：可直接发给开户行对公客户经理的《风控时间锁、日限额及企业手机银行移动复核申请单》。
* **[03. 服务器风控与开发需求规格书](./03-Architecture-Spec-server-risk-engine-spec.md)**
  * *大企业高吞吐架构*：交付 IT 或 ERP 实施商的《账户往来度三层分流、改号清零及 SHA-256 批次锁死开发规范》。
* **[04. 上线前红蓝演练验收清单](./04-Checklists-uat-and-security-checklist.md)**
  * *实战检验标准*：包含防篡改测试、改号清零测试、超时销毁测试与内网端口微隔离验收标准。

---

## 🚀 三阶段渐进式落地路线 (Roadmap)

* **Phase 1（1~2天 · 零代码止血）**：主备账户物理分池、日清日结、卸载服务器向日葵/ToDesk等远控软件、银行端开启时间锁与日限额。
* **Phase 2（3~5天 · 带外手机确权）**：开通“PC ERP制单 + 手机端推送确认（超时自动作废）”，彻底废掉深夜无人值守盗刷。
* **Phase 3（1~2周 · 智能分级吞吐）**：上线服务器侧“账户往来度自动识别”与“批次哈希锁死”，兼顾每日数千笔付款的效率与绝对安全。

---

## 📜 开源协议说明 (License)

本项目采用 **[CC BY-NC 4.0](https://creativecommons.org)** 协议开源：
* **允许**：任何企业、组织及个人均可**免费在内部使用、修改及部署**本指南中的制度与架构方案（请保留原作者 辽宁唐势科技有限公司 与 BEDCP 项目署名）。
* **禁止**：未经作者书面授权，任何机构或个人不得将本项目内容用于**直接商业售卖、付费培训教材或商业出版**。
