---
title: 'CreditPilot - 中国海关 AEO 与企业信用核查浏览器插件'
image: /uploads/illustrations/cuate/credit-pilot-showcase.png
date: 2026-11-27 00:00:00
tags: ["GitHub", "浏览器插件", "海关AEO", "贸易合规", "TypeScript", "React"]
description: "CreditPilot 是一款面向 Chrome 与 Microsoft Edge 的开源浏览器侧边栏插件，支持在中国海关企业进出口信用信息公示平台与信用中国之间自动化批量核查供应商 AEO 等级与信用风险，并一键导出 CSV 报表。"
summary: "在浏览器侧边栏维护可复用的企业名单，一键批量或单家核查中国海关 AEO 资质、行政处罚与信用中国风险记录。数据仅存本地扩展存储，支持七列 CSV 导出，专为贸易合规、采购与物流团队打造。"
seo:
  title: "CreditPilot：海关 AEO 与企业信用核查插件 | BlazorStudio"
  description: "了解开源浏览器插件 CreditPilot 如何帮助外贸合规、采购与物流团队自动化核查中国海关 AEO 认证状态、行政处罚及信用中国风险记录，并支持批量查询与 CSV 导出。"
slug: "credit-pilot-中国海关aeo与企业信用核查插件"
---

{{< brick_title >}}
{{< button "查看 GitHub 源码" "https://github.com/neozhu/credit-pilot" >}}
{{< /brick_title >}}

只要你的业务涉及中国供应商、报关行或物流服务商，就一定熟悉这套流程：打开**中国海关企业进出口信用信息公示平台**，输入企业名称，输验证码，查看记录；再打开**信用中国**，把同样的步骤重来一遍。当名单上有几十家企业，而且每个评审周期都要重复时，这就是一项实打实的时间黑洞。

**CreditPilot** 是一款开源的 **Chrome / Microsoft Edge 浏览器插件**，把这件重复劳动变成可复用的标准流程：企业名单只需保存一次，即可批量或逐家发起核查，并在同一个侧边栏里查看全部结果——包括海关记录中的 **AEO（经认证的经营者）企业类型**。

![CreditPilot 侧边栏与中国海关官方企业记录并排展示](/uploads/photos/credit-pilot/side-panel-overview.png)

*左侧为中国海关官方公示平台上的企业记录，右侧为 CreditPilot 侧边栏中的企业名单与核查结果。*

## 为什么团队选择 CreditPilot

- **加快供应商准入。** 对单家企业发起核查，在完成内部评审前先确认海关企业类型和已公示的相关记录。
- **定期复核合作伙伴。** 为供应商、报关行和物流服务商维护同一份企业名单，需要时随时在两个平台上重新核查。点击**重置**只会清空结果与进度，企业名单会保留。
- **便于存档与审计。** 将最新核查结果导出为 CSV，方便在表格中复核和内部跟踪。
- **本地优先，过程透明。** 企业名单与核查状态保存在浏览器扩展的本地存储中；所有查询都在你可见、可检查的浏览器标签页中直接访问官方网站。

## 可核查的内容

| 数据来源 | 侧边栏展示的字段 |
| --- | --- |
| [中国海关企业进出口信用信息公示平台](https://credit.customs.gov.cn/) | 海关资质信息摘要、企业类型、行政处罚记录、信用信息异常名录条目 |
| [信用中国](https://www.creditchina.gov.cn/) | 严重失信与经营异常的数量统计 |

## 在海关记录中识别 AEO 状态

经认证的经营者（Authorized Economic Operator，AEO）是指国际贸易供应链中，经海关管理部门依据其 AEO 制度认定的企业。该制度旨在提升供应链安全，并让符合条件的企业享受海关通关便利措施。可参阅[世界海关组织 AEO 简介](https://aeo.wcoomd.org/about)。

在中国，海关总署第 282 号令自 **2026 年 4 月 1 日**起，将**高级认证企业**和**认证企业**均认定为 AEO 企业（见[海关总署第 282 号令第八条](https://www.mofcom.gov.cn/zcfb/zgdwjjmywg/art/2026/art_d69ba97af14347fcae4072292b54eb7e.html)）。

完成海关查询后，请查看 CreditPilot 表格中的**企业类型**列。当插件识别出官方企业记录上的徽章时，就会显示对应类别。

| 海关记录上的徽章 | CreditPilot 中的企业类型 | 英文名称 |
| --- | --- | --- |
| ![高级认证企业红色徽章](/uploads/photos/credit-pilot/sub3-creditlvl-0.png) | 高级认证企业 | Advanced certified enterprise |
| ![认证企业绿色徽章](/uploads/photos/credit-pilot/sub3-creditlvl-1.png) | 认证企业 | Certified enterprise |

请使用准确的企业注册全称进行查询；凡是决策依赖 AEO 状态，都应在官方记录上再次确认企业类型。如果侧边栏显示为短横线（—），请到官方记录中核对分类。若海关平台更换了徽章图片，可在插件的**选项页**更新徽章映射。关于认证申请与认证标准，请以官方公告为准：[中国海关公示平台](https://credit.customs.gov.cn/) · [海关认证标准（2026 年第 34 号公告）](https://www.tid.gov.hk/en/tradecircular/files/2026/ci3922026a.pdf)。

## 工作原理

![CreditPilot 架构图：侧边栏发起核查，Service Worker 管理两个官方平台标签页，结果保存到本地存储并可导出 CSV](/uploads/illustrations/creditpilot-architecture-cn.svg)

由侧边栏发起核查后，插件的 Service Worker 会打开或复用官方平台标签页，内容脚本自动填入企业名称并读取可用字段，结果保存到本地扩展存储；侧边栏随后展示结果，并支持导出 CSV。

**验证码始终由你掌控。** 默认流程采用人工输入验证码：如果官网弹出验证码，你只需在官方页面完成并提交，CreditPilot 会在已打开的标签页中等待继续。若你启用了可选的海关验证码识别功能，插件会把验证码图片发送到所配置的服务，但最终的查询提交仍在官网由你完成。

## 如何完成一次企业核查

侧边栏界面使用中文标签，下面同时列出操作名称和对应的界面标签。

1. 输入企业注册全称，点击**添加**；不需要的条目可点击**删除**移除。
2. 点击**查海关**处理已保存的名单。CreditPilot 会打开或复用官方浏览器标签页，填入企业名称并读取可用字段。如果只想核查某一行，点击该企业旁的**海关**按钮。
3. 如果网站弹出验证码，请在官方页面完成并提交，并保持该标签页打开，CreditPilot 才能继续。
4. 点击**查信用中国**，把信用中国的结果补充到同一张表格中；也可以点击企业旁的**信用**按钮进行单家查询。
5. 查看结果，需要留存时点击**导出 CSV**。点击**停止**可结束正在进行的核查；准备重新开始时，点击**重置**即可清空结果与进度，同时保留企业名单。

## 结果解读与 CSV 导出

**通过**表示两个网站的查询均已完成、海关资质字段已成功加载，且四项被跟踪的风险计数均为零。对于警告和未能获取的字段，请先到来源网站核实，再采信结果。受平台改版、网络故障或页面加载不完整的影响，结果可能无法完整获取，因此凡是依赖最新信息的决策，请以官方记录为准。

导出的 CSV 共七列，顺序如下：

1. 企业名称
2. 海关资质
3. 行政处罚
4. 信用信息异常名录
5. 严重失信
6. 经营异常
7. 结果

> [!NOTE]
> 如果要形成 AEO 复核存档文件，请另行记录**企业类型**与查询日期——CSV 中不包含这两项。

## 安装 CreditPilot

你需要 Chrome 或 Microsoft Edge 浏览器，以及 [Node.js](https://nodejs.org/) 和 [pnpm](https://pnpm.io/)。在仓库根目录运行 `pnpm install`，然后按浏览器构建：

| 浏览器 | 构建命令 | 需加载的文件夹 |
| --- | --- | --- |
| Chrome | `pnpm build` | `.output/chrome-mv3` |
| Microsoft Edge | `pnpm build:edge` | `.output/edge-mv3` |

1. 在 Chrome 中打开 `chrome://extensions/`，或在 Edge 中打开 `edge://extensions/`。
2. 开启**开发者模式**，选择**加载已解压的扩展程序**。
3. 选择对应浏览器的构建文件夹。
4. 点击浏览器工具栏中的 **CreditPilot** 图标，即可打开侧边栏。

## 技术栈

CreditPilot 基于 **WXT**、**React**、**TypeScript**、**Chrome Manifest V3** 和 **Vitest** 构建。

| 命令 | 用途 |
| --- | --- |
| `pnpm dev` | 启动 Chrome 开发构建 |
| `pnpm dev:edge` | 启动 Microsoft Edge 开发构建 |
| `pnpm compile` | 检查 TypeScript 类型 |
| `pnpm test` | 运行测试套件 |
| `pnpm zip` | 将 Chrome 构建打包为 ZIP 文件 |

## 开源地址

CreditPilot 采用 MIT 许可证开源。如果它能帮你的合规、采购或物流团队每月节省几个小时，欢迎到 GitHub 点个 Star、用自己的供应商名单试一试，或者一起参与贡献：[github.com/neozhu/credit-pilot](https://github.com/neozhu/credit-pilot)。
