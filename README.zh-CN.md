# TikTok 广告管理平台（Ads Manager）用什么 IP：商务中心里一人一个，广告账户不用单配（2026）

**TikTok Ads Manager 是每个人用自己的 TikTok for Business 账号登录的，广告账户在商务中心（Business Center）里按角色分给这个人（管理员、操作员或分析师）。所以 IP 跟着人走，不跟着广告账户走。投放人员在稳定的办公室或家庭网络里工作，就不需要额外的 IP；有人在共用或经常变化的网络里工作（联合办公、酒店、公共的全局网络工具出口、地址常变的家庭宽带），就给这个人配一个静态 ISP IP，国家选他实际工作的国家，他负责这些账户期间一直用同一个。** 一家代理商 6 名投手、管 80 个客户广告账户，最多 6 个 IP。本仓库由 Proxy302 维护，我们出售这类代理。静态 ISP IP 30 天 7.99 美元，1 天 0.5 美元可以先测，所有国家同价。30 天及以上的静态 IP 是你独享的。IP 只让正当投放的广告主连接保持一致，改变不了 TikTok 的广告政策，撤销不了封停，也代替不了 TikTok 要求的任何验证。

> 本仓库由 Proxy302 维护，我们出售文中这类 IP，不是中立评测方。English: [README.md](README.md)

## TikTok for Business 的权限是怎么分的

商务中心用来集中管理公司的广告账户、TikTok 账号等资产，也在这里给人分权限。TikTok 商务帮助中心的说明：

| 层级 | 角色 | 能做什么 |
|---|---|---|
| 商务中心 | **管理员（Admin）**、**标准成员（Standard）** | 管理员拥有商务中心的全部权限；标准成员只处理分给自己的账户和资产（[角色说明](https://ads.tiktok.com/help/article/about-business-center-roles-and-permissions)） |
| 商务中心财务 | **财务分析师**、**财务经理**（在基础角色之上追加） | 查看财务记录，或者再加上管理余额、结算组和发票 |
| 广告账户 | **管理员**、**操作员（Operator）**、**分析师（Analyst）** | 管理员管设置、财务和权限；操作员建、改广告系列并看数据；分析师只看广告和数据（[资产权限](https://ads.tiktok.com/help/article/about-assets-and-asset-level-permissions)） |

加同事：在 **Users（用户）** 里点 **Add Members（添加成员）**，填对方邮箱、选角色；一个商务中心最多 4,000 名成员（[添加成员](https://ads.tiktok.com/help/article/add-users-tiktok-business-center)）。代理商要操作客户的广告账户：在 **Accounts → Advertiser accounts → Add advertiser account → Request Access** 里填广告账户 ID 申请，由账户所有者批准（[申请访问](https://ads.tiktok.com/help/article/request-access-to-ad-accounts-in-business-center)）。

所以没有人需要别人的密码，广告账户也没有自己的登录入口，自然不需要单独配 IP。

## 什么时候值得配固定 IP

| 情况 | 要不要 |
|---|---|
| 全员在公司办公室 | 不要 |
| 员工在家办公，宽带地址基本不变 | 不要 |
| 员工常在联合办公空间、酒店、客户现场 | 要，一人一个 |
| 家里宽带隔几天换一次公网地址 | 要，给这个人配 |
| 公司的全局网络工具从别的国家出去，或每天换出口 | 要：在这个人实际工作的国家有一个固定地址 |
| 想给同一个人多开几个 TikTok for Business 登录 | 换 IP 也不是好主意；把这个人加一次、给够角色就行 |

## 算一算要几个

| 团队 | 广告账户 | IP |
|---|---|---|
| 品牌方 2 名营销人员，在同一个办公室 | 3 | 0 |
| 品牌方 2 名营销人员，都远程、网络地址常变 | 3 | 2 |
| 代理商 6 名投手，大多在联合办公空间 | 80 个客户账户 | 最多 6 |
| 自由职业者 1 人，4 个客户，家里网络稳定 | 4 | 0 |

规则就一条：需要的人一人一个，广告账户、TikTok 账号、商务中心一个都不用单配。

## 选哪种 IP

| 方式 | 每天同一个地址吗 | 在 Ads Manager 里工作 |
|---|---|---|
| 公共的全局网络工具出口 | 不是，而且很挤 | 不合适 |
| 动态住宅代理 | 不是，本来就会变 | 登录后的工作不合适；不登录看公开页面可以 |
| 机房 IP | 是 | 能用，但一看就是服务器网段 |
| 静态 ISP IP | 整个租期内不变 | 合适 |

Proxy302 的静态 ISP IP 按个计价，所有国家同价：1 天 0.5 美元，30 天 7.99 美元，60 天 15.98 美元，90 天 23.97 美元。每个 IP 在购买时选 HTTP 或 SOCKS5。

黑五（11 月 24 日至 12 月 4 日，UTC+8）：静态 ISP 60 天 14 美元、90 天 18 美元，1 至 30 天价格不变。<!-- bf2026 -->

可选国家见 [proxy302.com/locations](https://proxy302.com/locations/)，价格见[中文站](https://proxy302.com/zh/)。国家选这个人工作的地方。广告投哪个市场，是在广告系列里设置的，跟 IP 无关。

## 配置步骤

1. **需要的人一人一个。** 浏览器里用选 HTTP；Chromium 内核浏览器不支持带账号密码的 SOCKS5。
2. **先确认出口**（USER、PASS、HOST、PORT 是占位符）：

   ```bash
   curl -sS -x "http://USER:PASS@HOST:PORT" https://ipinfo.io/json
   ```

   国家应是你买的国家，`org` 应是网络运营商。
3. **给 TikTok for Business 单独建一个浏览器配置**，在里面设代理。在这个配置里打开 `https://ipinfo.io/json`，结果应该一样。
4. **用你自己的账号登录**，电脑上只在这个配置里打开商务中心和 Ads Manager。
5. **请管理员把你加进商务中心**并分配你负责的广告账户，没必要时给操作员或分析师，不给管理员。
6. **开启两步验证**，如果还没开的话。
7. **别让 IP 断掉**：到期前续费，或打开自动续费。续费地址不变；过期后 IP 被收回，再买就是新地址。

## 广告账户被封停时

这跟 IP 没有关系。TikTok 自己给的步骤（[封停账户排查](https://ads.tiktok.com/help/article/how-to-troubleshoot-a-suspended-ad-account-on-tiktok)，2025 年 4 月更新）：

- 在被封停的账户里申诉：**? Help → Submit ticket → Account/Ad Review → Account Review → Account Suspension Appeal**。
- 封停后 180 天内必须提交申诉；TikTok 称一般两个工作日内答复。
- TikTok 要求申诉审核期间不要新建广告账户。

换 IP、换浏览器、另开商务中心，都改变不了这些。

## 常见问题排查

| 现象 | 可能原因 | 怎么办 |
|---|---|---|
| 反复要求登录验证 | 有时走代理有时不走，或两个浏览器都登录 | TikTok for Business 只放在一个配置里 |
| 一个投手的会话出现在另一个投手的 IP 上 | 浏览器配置连同代理设置一起被克隆了 | 一个人、一个配置、一个 IP，逐个核对出口 |
| 某天早上 Ads Manager 打不开 | IP 到期了 | 早点续费或打开自动续费 |
| 提示 `407 Proxy Authentication Required` | 浏览器里的代理账号密码不对 | 从控制台重新复制 |
| Chrome 用 SOCKS5 IP 页面空白 | Chrome 不支持带密码的 SOCKS5 | 浏览器用 HTTP IP |

## 常见问题

**每个广告账户都要一个 IP 吗？**
不用。广告账户是商务中心里的资产，一个人用一个账号就能进入分给他的所有账户。

**IP 要放在广告投放的国家吗？**
不用。定向是广告系列的设置，IP 应该在登录的人工作的国家。

**TikTok 要求验证企业信息，代理能帮上忙吗？**
不能。用公司的真实资料完成验证，代理不参与这件事。

**两个投手共用一个 IP 行吗？**
一人一个，各自的会话才是各自的。

**手机上的 TikTok App 也要走这个 IP 吗？**
不用。你自己手机上的 TikTok App 用手机本身的网络就行。固定 IP 是给你在商务中心和 Ads Manager 里工作的那个浏览器用的。

**有免费试用吗？**
没有。最便宜的测试方式是买 1 个静态 ISP IP 用 1 天，0.5 美元。

## 相关

- [TikTok 静态 IP 怎么买？买之前要定的 5 件事](https://github.com/proxy302/proxy-guides/blob/main/tiktok-static-ip-buy-zh/README.md)
- [美国、英国 TikTok Shop 卖家账号用什么 IP](https://github.com/proxy302/tiktok-shop-seller-ip-us-uk/blob/main/README.zh-CN.md)
- [Facebook 广告账户用什么 IP](https://github.com/proxy302/facebook-ads-account-ip/blob/main/README.zh-CN.md) · [团队打理 YouTube 频道用什么 IP](https://github.com/proxy302/youtube-channel-manager-ip/blob/main/README.zh-CN.md)

*事实核对于 2026 年 11 月 27 日。*
