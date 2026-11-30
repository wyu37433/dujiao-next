# Dujiao-Next 项目介绍素材

Dujiao-Next 是一套开源数字商品商城。买家可浏览商品、下单、付款和查询交付结果，运营人员可在独立后台管理商品、库存、订单和支付渠道。卡密商品可以自动交付，也支持需要运营人员处理的人工交付场景。

项目截图来自本仓库的 [`caf9b28`](https://github.com/wyu37433/dujiao-next/commit/caf9b2840d3b056055815d5153990f50dc160266)，使用本地演示商品、订单和渠道。标为「官网」或「官方 Demo」的图是公开页面，实际启用的第三方渠道取决于部署配置。

## 商城和运营后台

| Classic | Vault | Atelier |
| --- | --- | --- |
| [![Classic 商品中心](storefront/classic-products.png)](storefront/classic-products.png) | [![Vault 商品中心](storefront/vault-products.png)](storefront/vault-products.png) | [![Atelier 商品中心](storefront/atelier-products.png)](storefront/atelier-products.png) |

| 画面 | 演示时可以讲什么 | 素材 |
| --- | --- | --- |
| Classic 商品中心 | 分类导航和默认商品卡片 | [PNG](storefront/classic-products.png) |
| Vault 商品中心 | 同一批商品在 Vault 模板中的布局 | [PNG](storefront/vault-products.png) |
| Atelier 商品中心 | 商品搜索和规格表入口 | [PNG](storefront/atelier-products.png) |
| 商品详情 | 规格、价格、可购数量和自动交付标记 | [PNG](storefront/product-detail.png) |
| 游客结算 | 商品和金额确认、游客联系方式和支付渠道选择 | [PNG](storefront/checkout.png) |
| 运营仪表盘 | 订单、交易和运营概览 | [PNG](admin/dashboard.png) |
| 商品管理 | 商品上下架、库存和交付类型 | [PNG](admin/products.png) |
| 订单管理 | 按状态、时间等条件查单 | [PNG](admin/orders.png) |
| 卡密库存 | 管理自动交付使用的卡密库存 | [PNG](admin/card-secrets.png) |
| 支付渠道 | 集中管理网关与启用状态 | [PNG](admin/payment-channels.png) |
| Telegram Bot 设置 | 机器人接入、状态与通知管理入口 | [PNG](admin/telegram-bot.png) |
| 上游官方 Demo | 带有 Banner 和演示数据的完整商城首页 | [JPG](storefront/upstream-demo.jpg) · [官方 Demo](https://demo.dujiao-next.com/) |

相关源码和文档见 [商城模板](../../frontend/user/src/templates/registry.ts)、[后台页面](../../frontend/admin/src/router/index.ts) 和 [交付与运营指南](https://dujiao-next.com/guide/admin-guide)。

## 品牌和软件界面

| NIUB.ME 官网 | DujiaoPay 官网 |
| --- | --- |
| [![NIUB.ME 官网](brand/niub.jpg)](brand/niub.jpg) | [![DujiaoPay 官网](brand/dujiaopay.jpg)](brand/dujiaopay.jpg) |

| 品牌或软件 | 在演示中的用途 | 素材与出处 |
| --- | --- | --- |
| Dujiao-Next | 项目封面、前后台界面 | [项目 Logo](../../frontend/user/public/dj.svg) · [官方文档](https://dujiao-next.com/) |
| NIUB.ME | README 列出的自营旗舰店，可用作店面案例 | [官网截图](brand/niub.jpg) · [仓库品牌图](../partners/niub.png) · [NIUB 官网](https://niub.me/) |
| DujiaoPay | 生态支付网关，适合讲稳定币收银台和到账通知 | [官网截图](brand/dujiaopay.jpg) · [DujiaoPay 官网](https://www.dujiaopay.com/) |
| EPUSDT / GM Pay | 独立网关，配合项目后台的 EPUSDT 演示渠道讲解 | [官网截图](brand/epusdt.jpg) · [EPUSDT 官网](https://www.epusdt.com/zh/) · [源代码](https://github.com/GMWalletApp/epusdt) |
| Telegram | App 界面用于介绍 Bot 和 Mini App 所在的平台 | [Logo SVG](brand/telegram.svg) · [会话列表](brand/telegram-chats.jpg) · [群聊](brand/telegram-group.jpg) · [官方素材页](https://telegram.org/tour/screenshots) · [Mini App 官方示例](https://core.telegram.org/bots/webapps) |

Telegram 两张 App 截图原图由官方以 CC0 发布。Logo 按官方素材页的用途说明引用。DujiaoPay 图展示公开官网的收款示意，图中的二维码和完整地址已遮盖。

## 其他渠道和软件的官方界面参考

下表可从官方资料直接打开对应界面或品牌资源。需要在 PPT 里放大外部品牌界面时，可从对应页面取图并带上出处。部分渠道的界面随商户配置和设备变化。

| 渠道或软件 | 值得找的界面 | 官方参考 |
| --- | --- | --- |
| 支付宝 | PC 收银台和扫码入口 | [开放平台产品介绍与界面示例](https://developer.alibaba.com/docs/doc.htm?articleId=105898&docType=1&treeId=270) |
| 微信支付 | Native 扫码、确认付款、支付成功界面 | [商户平台配图](https://pay.wechatpay.cn/doc/v3/merchant/4012791874) |
| PayPal | 支付按钮与弹窗结账流程 | [PayPal Checkout](https://developer.paypal.com/checkout) · [买家界面说明](https://developer.paypal.com/v5/checkout/getting-started/#user-experience) |
| Stripe | 托管收银台和嵌入式表单 | [Checkout 界面对比](https://docs.stripe.com/payments/checkout) · [托管收银台图](https://b.stripecdn.com/docs-statics-srv/assets/checkout-hosted-hover.6ee5a154986ffc216c034a47b7b0d65e.png) |
| 易支付（EPay） | 具体收银台由实际服务商提供 | [项目支付指南](https://dujiao-next.com/payment/guide) |
| BEpusdt | 开源链上收款软件与收银台模式 | [官方项目](https://github.com/v03413/BEpusdt) |
| TokenPay | 开源代币收款软件 | [官方项目](https://github.com/LightCountry/TokenPay) |
| OKPay | 项目中的可配置支付渠道 | [项目支付指南](https://dujiao-next.com/payment/guide) |
| WhatsApp | 站点可配置的客服跳转入口 | [官方聊天按钮示例](https://faq.whatsapp.com/5913398998672934/) |
| Google 登录 | 第三方登录按钮和品牌素材 | [Google Identity 品牌规范](https://developers.google.com/identity/branding-guidelines) |
| 飞书 | 应用机器人消息界面 | [飞书开放平台](https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1/message/create) |
| Cloudflare Turnstile | 注册或登录等场景里的可选验证组件 | [官方组件界面配置](https://developers.cloudflare.com/turnstile/get-started/client-side-rendering/widget-configurations/) |

源码对应关系见 [支付渠道编辑器](../../frontend/admin/src/views/admin/components/PaymentChannelModal.vue)、[站点认证配置](../../config.yml.example)、[通知配置界面](../../frontend/admin/src/views/admin/Notifications.vue) 和 [验证码配置界面](../../frontend/admin/src/views/admin/components/SettingsCaptchaTab.vue)。

## 介绍顺序

| 页面 | 一句话讲解 | 主图 |
| --- | --- | --- |
| 1 · 项目定位 | 一个系统跑通数字商品从上架到交付的流程 | [官方 Demo 首页](storefront/upstream-demo.jpg) |
| 2 · 商城模板 | 同一套商品数据可呈现为三种店面 | [Classic](storefront/classic-products.png) · [Vault](storefront/vault-products.png) · [Atelier](storefront/atelier-products.png) |
| 3 · 买家体验 | 选规格、确认订单，再选择付款方式 | [商品详情](storefront/product-detail.png) · [游客结算](storefront/checkout.png) |
| 4 · 商家运营 | 商品、订单和卡密库存集中管理 | [运营仪表盘](admin/dashboard.png) · [卡密库存](admin/card-secrets.png) |
| 5 · 支付与 Telegram | 按站点需求接入支付网关与 Telegram 入口 | [支付渠道](admin/payment-channels.png) · [Telegram Bot 设置](admin/telegram-bot.png) |
| 6 · 店面案例 | NIUB.ME 展示项目的实际店面形态 | [NIUB 官网截图](brand/niub.jpg) |
