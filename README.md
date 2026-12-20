# email-campaign

静态邮件页面仓库，用于 Zoho Campaigns 营销活动（Hongxiu Swimwear / 红袖）。
每封邮件一个独立目录，Coolify 静态站点部署在 `https://email.wearhongxiu.com`。

## 结构

```
email-campaign/
├── index.html                  # 入口页：所有邮件的可视化索引
├── README.md                   # 活动清单（本文件）
├── images/                     # 共享图片素材（绝对 URL 引用）
├── templates/
│   └── base-template.html      # 基础邮件模板（复制它开新邮件）
└── campaigns/
    └── 2026-08-oem-odm-01/     # 每封邮件一个目录
        └── index.html
```

## 活动清单

| 活动 | 目录 | 页面 URL | Zoho campaign_id | 状态 |
|---|---|---|---|---|
| Hongxiu Swimwear OEM-ODM Campaign 01 | `campaigns/2026-08-oem-odm-01/` | <https://email.wearhongxiu.com/campaigns/2026-08-oem-odm-01/> | 31089000000164552 | Draft |
| Wholesale Swimwear Campaign 01 | `campaigns/2026-08-wholesale-swimwear/` | <https://email.wearhongxiu.com/campaigns/2026-08-wholesale-swimwear/> | 31089000000162826 | Draft（未发送） |

| Weekly New Arrivals — 2026-W36 | `campaigns/2026-W36-new-arrivals/` | <https://email.wearhongxiu.com/campaigns/2026-W36-new-arrivals/> | 3zc4f9553847b791c595eb866dda0b61eda9ef85fd76c204698d1829bd20963403 | Draft（未发送） |
<!-- WEEKLY:2026-W36-new-arrivals:ZOHO=3zc4f9553847b791c595eb866dda0b61eda9ef85fd76c204698d1829bd20963403 -->

| Weekly New Arrivals — 2026-W37 | `campaigns/2026-W37-new-arrivals/` | <https://email.wearhongxiu.com/campaigns/2026-W37-new-arrivals/> | 3z857867e8c1892843800a2a1cdcfe856206e97a0490ae6f96d27f336695457da3 | Draft（未发送） |
<!-- WEEKLY:2026-W37-new-arrivals:ZOHO=3z857867e8c1892843800a2a1cdcfe856206e97a0490ae6f96d27f336695457da3 -->

| Weekly New Arrivals — 2026-W38 | `campaigns/2026-W38-new-arrivals/` | <https://email.wearhongxiu.com/campaigns/2026-W38-new-arrivals/> | 3z28ab1b0f6466b98f79f85bdaea0edfa85a18796183dc8305b2426ceba0e89a61 | Draft（未发送） |
<!-- WEEKLY:2026-W38-new-arrivals:ZOHO=3z28ab1b0f6466b98f79f85bdaea0edfa85a18796183dc8305b2426ceba0e89a61 -->

| Weekly New Arrivals — 2026-W39 | `campaigns/2026-W39-new-arrivals/` | <https://email.wearhongxiu.com/campaigns/2026-W39-new-arrivals/> | 3z13fdc773af0bbf88d01d6beb521719c1fb354526ce138359535b3c07d4a9beb7 | Draft（未发送） |
<!-- WEEKLY:2026-W39-new-arrivals:ZOHO=3z13fdc773af0bbf88d01d6beb521719c1fb354526ce138359535b3c07d4a9beb7 -->

| Weekly New Arrivals — 2026-W40 | `campaigns/2026-W40-new-arrivals/` | <https://email.wearhongxiu.com/campaigns/2026-W40-new-arrivals/> | 3z2c30b1012740e41897a1c2080baf20153565d7b38af13aa5a46fca0dded79c33 | Draft（未发送） |
<!-- WEEKLY:2026-W40-new-arrivals:ZOHO=3z2c30b1012740e41897a1c2080baf20153565d7b38af13aa5a46fca0dded79c33 -->

| Weekly New Arrivals — 2026-W42 | `campaigns/2026-W42-new-arrivals/` | <https://email.wearhongxiu.com/campaigns/2026-W42-new-arrivals/> | 3z5cd4d9c6194e4afd906ff04458b1e6e40d67f57a224a86dc3f0cea029037a802 | Draft（未发送） |
<!-- WEEKLY:2026-W42-new-arrivals:ZOHO=3z5cd4d9c6194e4afd906ff04458b1e6e40d67f57a224a86dc3f0cea029037a802 -->

| Weekly New Arrivals — 2026-W43 | `campaigns/2026-W43-new-arrivals/` | <https://email.wearhongxiu.com/campaigns/2026-W43-new-arrivals/> | 3z01a47c394c0ce4282954023b3d387815c1dea2d673b336a3c44d261cc243cae1 | Draft（未发送） |
<!-- WEEKLY:2026-W43-new-arrivals:ZOHO=3z01a47c394c0ce4282954023b3d387815c1dea2d673b336a3c44d261cc243cae1 -->

| Weekly New Arrivals — 2026-W44 | `campaigns/2026-W44-new-arrivals/` | <https://email.wearhongxiu.com/campaigns/2026-W44-new-arrivals/> | 3zb33d24a912a87b7ebfb1ce74640fb4bfcf15b9fc2411bf50c26d61ab89c2f7ae | Draft（未发送） |
<!-- WEEKLY:2026-W44-new-arrivals:ZOHO=3zb33d24a912a87b7ebfb1ce74640fb4bfcf15b9fc2411bf50c26d61ab89c2f7ae -->

| Weekly New Arrivals — 2026-W45 | `campaigns/2026-W45-new-arrivals/` | <https://email.wearhongxiu.com/campaigns/2026-W45-new-arrivals/> | 3z3fc87f2d1fa4ff30f132905857200b502e246c32e673cace1488a6eed86d1fbd | Draft（未发送） |
<!-- WEEKLY:2026-W45-new-arrivals:ZOHO=3z3fc87f2d1fa4ff30f132905857200b502e246c32e673cace1488a6eed86d1fbd -->

| Weekly New Arrivals — 2026-W46 | `campaigns/2026-W46-new-arrivals/` | <https://email.wearhongxiu.com/campaigns/2026-W46-new-arrivals/> | 3zffdf2d71b60788c4cf5902b373dc96c133afd8c8350542d0c947327bc7419f0c | Draft（未发送） |
<!-- WEEKLY:2026-W46-new-arrivals:ZOHO=3zffdf2d71b60788c4cf5902b373dc96c133afd8c8350542d0c947327bc7419f0c -->

| Weekly New Arrivals — 2026-W47 | `campaigns/2026-W47-new-arrivals/` | <https://email.wearhongxiu.com/campaigns/2026-W47-new-arrivals/> | 3zee01174a0d3870563d541b28d67c12b9832cd043e8ef01e73963ae04547ef8b0 | Draft（未发送） |
<!-- WEEKLY:2026-W47-new-arrivals:ZOHO=3zee01174a0d3870563d541b28d67c12b9832cd043e8ef01e73963ae04547ef8b0 -->

| Weekly New Arrivals — 2026-W48 | `campaigns/2026-W48-new-arrivals/` | <https://email.wearhongxiu.com/campaigns/2026-W48-new-arrivals/> | 3z3ce4052b3f00fa787ddbbe988bf8de718f12146be79937e71fbe70dd850a6b99 | Draft（未发送） |
<!-- WEEKLY:2026-W48-new-arrivals:ZOHO=3z3ce4052b3f00fa787ddbbe988bf8de718f12146be79937e71fbe70dd850a6b99 -->

| Weekly New Arrivals — 2026-W49 | `campaigns/2026-W49-new-arrivals/` | <https://email.wearhongxiu.com/campaigns/2026-W49-new-arrivals/> | 3zcafc360a75561e7e2f9e973a459430c6db4d06e370311aefe4e9c914a3bb2a23 | Draft（未发送） |
<!-- WEEKLY:2026-W49-new-arrivals:ZOHO=3zcafc360a75561e7e2f9e973a459430c6db4d06e370311aefe4e9c914a3bb2a23 -->

| Weekly New Arrivals — 2026-W50 | `campaigns/2026-W50-new-arrivals/` | <https://email.wearhongxiu.com/campaigns/2026-W50-new-arrivals/> | 3z2b2ee0232b6fe04b711924ae4b989a6a3ada51b888b944b0baa62f4abca92491 | Draft（未发送） |
<!-- WEEKLY:2026-W50-new-arrivals:ZOHO=3z2b2ee0232b6fe04b711924ae4b989a6a3ada51b888b944b0baa62f4abca92491 -->

| Weekly New Arrivals — 2026-W51 | `campaigns/2026-W51-new-arrivals/` | <https://email.wearhongxiu.com/campaigns/2026-W51-new-arrivals/> | 3zcff20c2f7887c616fa314d43bf92da6038ee4ecf41fd28add0e84136d19a3639 | Draft（未发送） |
<!-- WEEKLY:2026-W51-new-arrivals:ZOHO=3zcff20c2f7887c616fa314d43bf92da6038ee4ecf41fd28add0e84136d19a3639 -->

## 新建邮件的流程

1. 复制 `templates/base-template.html` 到 `campaigns/YYYY-MM-short-name/index.html`
2. 修改正文；保留合并标签 `$[FNAME|friend]$`（联系人名字）和 `$[LI:UNSUBSCRIBE]$`（退订链接）
3. 图片统一用绝对 URL：`https://email.wearhongxiu.com/images/<file>`
4. 提交并推送（Coolify 自动部署），确认页面可访问
5. 用 Zoho Campaigns API 以 `content_url` 创建草稿活动（不要直接发送）
6. 在本表登记映射，并把入口页 `index.html` 加上卡片

## 部署

Coolify 静态站点（nginx:alpine），域名 `https://email.wearhongxiu.com`。
修改任意文件后 push 到 `main` 分支，Coolify 自动重新部署；也可通过 API 手动触发。

## 注意

- 目录名即活动名，确定后不要改名（Zoho 内容在创建时抓取存储，无更新接口）
- 每个活动的 `content_url` 必须指向其独立目录 URL
- 邮件一律使用 table 布局 + 内联样式，保持邮件客户端兼容
