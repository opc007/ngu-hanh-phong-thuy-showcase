# Ngũ Hành Phong Thủy · 五行风水

**AI 看手相 · 八字 · 风水靓号 · 开运商城 —— 面向越南用户的 Zalo Mini App / H5**

越南语 + 中文双语界面，用户端是 Zalo 小程序（同时提供 H5 网页版），运营方用电脑网页版后台管理，手机上也能管。

> 本仓库仅作**产品介绍与宣传展示**，不含任何源代码、账号、密钥或配置。

---

## 产品截图

<p align="center">
  <img src="assets/shot-home-zh.jpg" width="190" alt="首页（中文）" />
  <img src="assets/shot-home-vi.jpg" width="190" alt="首页（越南语）" />
  <img src="assets/shot-palm.jpg" width="190" alt="AI 掌纹描线" />
  <img src="assets/shot-bazi.jpg" width="190" alt="八字五行" />
</p>

<p align="center">
  <img src="assets/shot-number.jpg" width="190" alt="号码风水" />
  <img src="assets/shot-calendar.jpg" width="190" alt="万年历与黄道吉日" />
  <img src="assets/shot-wallpaper.jpg" width="190" alt="生辰开运壁纸" />
  <img src="assets/shot-wallpaper-4k.jpg" width="190" alt="4K 壁纸成品" />
</p>

<p align="center">
  <img src="assets/shot-shop.jpg" width="190" alt="风水阁商城" />
  <img src="assets/shot-product.jpg" width="190" alt="商品详情" />
  <img src="assets/shot-sims.jpg" width="190" alt="风水靓号" />
  <img src="assets/shot-vip.jpg" width="190" alt="VIP 会员" />
</p>

<p align="center">
  <img src="assets/shot-lecture.jpg" width="190" alt="天机讲堂" />
</p>

### 运营后台（电脑网页版）

<p align="center">
  <img src="assets/shot-admin-dashboard.jpg" width="100%" alt="后台看板" />
</p>
<p align="center">
  <img src="assets/shot-admin-products.jpg" width="100%" alt="后台商品管理" />
</p>

---

## 能做什么

### 用户端

| 功能 | 说明 |
|---|---|
| **AI 掌纹** | 拍照或从相册选一张手掌照片（支持 iPhone 的 HEIC 等常见格式），AI 在真实照片上描出感情、智慧、生命、事业四条线并给出解读，可生成分享卡 |
| **八字五行** | 输入生辰，免费看五行与基本盘，流式输出解读；深度版可从历史记录里解锁 |
| **号码风水** | 手机号、车牌等号码的吉凶评测，含天医、生气、延年、伏位、绝命等星位 |
| **万年历** | 农历、节气、黄道吉日、宜忌，每日免费 |
| **五行养生** | 按当季节气与个人五行给出养生建议 |
| **每日签到 · 邀请** | 签到领 Xu，连签有额外奖励；邀请好友双方得奖励 |
| **4K 生辰开运壁纸** | 按生辰五行生成专属文案与 4K 壁纸，可保存到相册 |
| **天机讲堂** | 神仙诞辰日历与双语文章，文内可直接跳转相关商品 |
| **风水阁商城** | 手串、沉香、风水石、盲盒、电子符；按五行推荐，购物车、地址簿、货到付款 / 在线支付、Xu 抵扣、订单追踪、退货退款 |
| **风水靓号** | 按八字推荐 SIM 号码，按运营商与尾号筛选，在线下单 |
| **VIP 会员** | 月卡 / 季卡 / 年卡：立得 Xu、测算折扣、商城折扣与包邮、年卡每月壁纸券 |
| **Xu 钱包** | 多档充值，支持越南本地支付与 PayPal |
| **双语** | 越南语 / 中文一键切换 |

### 运营后台

- **电脑网页版**：左侧分组导航、宽屏表格与表单；**手机上同样可登录管理**，布局自动适配。
- 看板、商城订单与发货、商品与库存流水、文章与 AI 批量生成、VIP 套餐、靓号库、用户与退款、价格与充值档位、商城配置、支付渠道、AI 模型、邀请、审计日志。
- 后台界面同样支持中文 / 越南语切换。

---

## 产品特点

- **真实 AI**：掌纹、八字、号码解读使用大模型；AI 出错时不扣费、不保存假结果，用户可一键重试。
- **隐私与合规**：掌纹照片默认最多保留 7 天并自动清理，用户可一键删除全部数据；文案按“文化参考”口径，不做医疗、投资等承诺。
- **商用级细节**：Xu 余额记账、支付回调验签与防重放、库存预占与流水、订单状态机、后台操作审计、登录与 AI 接口限流、AI 熔断、安全响应头。
- **多端同源**：同一套后端同时服务 Zalo Mini App 与 H5；后续可对齐到其他小程序和 App。
- **质量保障**：后端 176 项接口断言、用户 + 管理员双窗口 96 项全链路真实浏览器测试、64 张双语界面截图走查，另有四种屏幕宽度的自动布局检查。

---

## 技术概览

React + Vite + zmp-ui（前端）· Express + TypeScript + Prisma（后端）· OpenAI 兼容的大模型接口 · SiuuPay / PayPal 支付 · GHN / GHTK 物流回调。

---

## 说明

- 掌纹、八字、风水等内容属于传统文化与娱乐参考，**不构成**医疗、法律、投资等任何专业建议。
- 本仓库为宣传展示用途，源码为私有仓库。如需合作或试用，请通过仓库 Issues 留言。
