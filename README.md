> 📚 本文精简版与其他 AI 订阅付款教程见合集站 [AI 订阅海外付款教程](https://shiqi446-blip.github.io/)（本篇：[网页版](https://shiqi446-blip.github.io/gemini-google-ai-payment/)）

# Gemini 会员怎么付款：Google AI Pro 被拒、绑卡验证扣款过不了、卡上 GOOGLE*ONE 21M 是什么（2026 年 12 月复查）

> 核实日期：2026-12-22（北京时间）。价格、规则以各服务官方页面为准，可能随时调整。

先给答案：**Gemini 的付费档不在 Gemini 里单独收钱，而是挂在 Google One 下面，扣的是你 Google 付款资料里的那张卡。** 卡上显示的商户名是 GOOGLE*ONE 加一串代码（01M、21M、04M 等），不会出现「Gemini」字样。

付款卡住多半在三处：绑卡时的「验证码扣款」过不去；卡里的钱不够含税、含汇率的那一笔；续费日余额不够、Google 开始反复重扣。前两个能提前避开，第三个补上钱就能恢复。

---

## 现在各档多少钱（美国页）

Google 现在把 Gemini 会员叫作 Google AI 方案，和 Google One 存储合在一起卖。以下是 [gemini.google 美国订阅页](https://gemini.google/us/subscriptions/) 的标价，不含税：

| 方案 | 美区月价 | 官方页面写的主要区别 |
| --- | --- | --- |
| Google AI Plus | $4.99 起 | 用量比免费版高一些，以加存储为主 |
| Google AI Pro | $19.99 | 主力付费档，可用 Pro 模型，5 TB 存储 |
| Google AI Ultra（5x） | $99.99 | 用量约为 AI Pro 的 5 倍 |
| Google AI Ultra（20x） | $199.99 | 用量约为 AI Pro 的 20 倍 |

价格跟着地区走：从加拿大打开 [one.google.com](https://one.google.com/about/plans) 看到的是加元价，日区、港区账号按日元、港币标价。**你在自己结算页看到的数字才算数。**

比付款更靠前的是地区：Google One 帮助中心写明，能不能订看 Google Play 所在国家或地区；Google AI Pro 可用地区列表里有香港、澳门、台湾，没有中国大陆。地区由 Google 判断，和用哪张卡无关——卡能扣上，不代表账号符合服务条件。

---

## 在 Gemini / Google One 里怎么订

1. 用电脑浏览器打开 gemini.google 订阅页或 one.google.com，选 Plus / Pro / Ultra，点 Get started。
2. 付款弹窗里添加卡：卡号、有效期、CVC，账单地址照卡片资料填。
3. 确认金额后只点一次订阅。失败了先看报错，别换着卡连续试。
4. 成功后到 one.google.com 的设置里看下次扣款日；以后换卡也在这里点 Change payment method。

**手机上订是另一回事。** 安卓 App 里订阅走 Google Play 内购，用的是同一套 Google 付款资料；iPhone App 里订阅走 Apple ID，和 Google 付款资料无关。同一个账号别在网页和 App 里各订一次。

> 一句话的实操建议：Google 付款资料的国家建好后不能改，只能新建。动手前先在 payments.google.com 设置里看清是哪个国家。

---

## 卡上 GOOGLE*ONE 21M / 04M / 01M 是什么

全是 Google One 的扣款，Gemini 会员也走这里。现在卡上商户名多为「GOOGLE*ONE + 代码」，后面的城市（MOUNTAIN VIEW、TOKYO、SINGAPORE 等）都是 Google 的收款主体，不代表被盗刷。

Google 没有公开这些代码的含义。按卡上扣款金额对照（推断，非官方说法）：

| 代码 | 常见金额 | 对得上的方案 |
| --- | --- | --- |
| 01M | $19.99，也见过 $4.99 | Google AI Pro，偶尔是 AI Plus |
| 21M | $99.99 | Google AI Ultra 5x |
| 04M | $199.99 | Google AI Ultra 20x |
| 05M | $4.99 等小额 | 部分对得上 AI Plus |

最准的核对方法：在 one.google.com 会员页或 payments.google.com「订阅和服务」里看自己订的档位，金额对得上就是自己的订阅。

---

## 绑卡时的小额验证扣款，为什么常过不去

Google 绑卡时，卡上可能出现两类小额记录，性质完全不同：

| 卡上显示 | 金额 | 是什么 | 怎么处理 |
| --- | --- | --- | --- |
| GOOGLE *TEMPORARY HOLD、GOOGLE *CHROME TEMP | 约 $1 | 加卡时的临时授权，Google 写明不收钱 | 不用管，过后撤销 |
| GOOGLE* + 3 位字母数字 + 6 位数字 | 美元一般 $1.95 | 「验证付款方式」的临时扣款，6 位数字就是验证码 | 扣上了把验证码填回 payments.google.com |

麻烦在第二种。这笔验证扣款被归到「数字商品：游戏」类目（MCC 5816），不少发卡银行整类不放行。Pink Card 团队自己发出的卡上，12 月初统计的近 45 天记录里，这类扣款约 98% 被拒、其余被撤销，没有一笔通过，被拒原因多为「商户类型受限（MCC restricted）」。

所以实操上：

- **能选上传证件验证的，先选它**，别选「临时扣款拿验证码」；
- 没有别的验证方式，别反复点「重新发送」，直接回 Gemini / Google One 订阅页付款——订阅扣款走的是另一个商户类目，验证码被拒不等于这张卡在 Google 上用不了。

---

## 被拒了怎么查：按报错和卡上原因分

**屏幕上有 OR- 开头的代码**（来自 Google Pay 帮助中心的分组）：

- OR-CCSEH-22 / 32：发卡方拒付，或卡没开通境外网上交易；
- OR-CCSEH-05、OR-BAIH-01 等：官方写法是等 2 天再付，不行联系 Google 支持，别反复换卡；
- OR-BAIH-08：这张卡关联的 Google 账号太多，只能换卡；
- BM-CPEC-02、OR-IEH-01 等：要验证身份或付款信息，到 payments.google.com 点 Verify。

**屏幕上没代码、卡的交易记录里有原因**：

- cumulative amount limit、maximum single transaction value、Insufficient funds：这一笔比卡里可用的钱多。Pink Card 卡上 Google One 被拒的扣款，约 97% 是这个原因；
- This MCC has been restricted：多半就是上一节的验证码扣款；
- Blocked：卡已停用，换一张能用的卡。

**外币扣款为什么金额偏高或对不上。** 约三成 Google One 扣款按当地货币结算（日元、港币等），美元卡按当天汇率折算，带零头，每个月都可能不一样。部分账单地区还要加税。**卡里按「标价 + 一成税 + 汇率余量」留钱，不要刚好等于标价。**

---

## 续费失败：Google 大约每 12 小时重扣一次

Google 写明，续费没扣上会先进 7 天宽限期（会员照常用、Google 反复重试），之后暂停，一直付不上会被取消；续费前最多 48 小时可能先占一笔授权。

在 Pink Card 卡上观察到：余额不够被拒后，Google 大约每 12 小时再扣一次，补上钱后下一次重扣就成功，不用重新订阅。

> 一句话的实操建议：续费日前 2 天把余额留够。已经在被重扣的，先补钱，别急着删卡重订。

---

## 付款路径对比

| 方式 | 优点 | 你要承担的代价 |
| --- | --- | --- |
| 本人名下、支持地区发行的信用卡 / 借记卡 | 最干净，账号和付款都在自己手里 | 门槛高；地区、账单地址要对得上 |
| Google Play 礼品卡 / 余额（部分地区） | 官方渠道 | 只限部分地区，币种要和账号一致，不能跨区用 |
| 预付虚拟卡（如 PinkWallet 旗下 Pink Card） | 不用海外银行账户，订阅在自己账号上 | 有开卡费、月费等成本；验证码扣款这类类目受限；要自己盯余额 |
| 代订阅 / 代充 | 不用自己处理付款 | 要交出账号登录信息；渠道来源无法核实，续费掉线时售后取决于商家 |
| 拼车 / 共享成员 | 分摊费用 | 付款和账号不在你手里，主账号停了你也停 |
| 海外地区商店账号 | 能走当地付款方式 | 要维护另一个地区的账号和付款资料，换区规则多 |

有能用的本人海外卡，直接用它。剩下几条路的分水岭在于：**你是想把订阅放在自己的 Google 账号上，还是愿意把账号或付款交给别人处理。**

---

## Pink Card 是什么、费用多少、短板是什么

利益相关：本文由 Pink Card 团队整理，这一节讲的是我们自己的产品。

[Pink Card](https://pinkcard.cc/?s=github&c=gh05) 是 PinkWallet 旗下的美元预付虚拟卡（Mastercard / Visa），运营方是加拿大本地金融科技公司 Pink Wallet Technology Inc.，在加拿大 FINTRAC 登记为货币服务商（MSB，注册号 C100001073，可在 [FINTRAC 官方查询页](https://fintrac-canafe.canada.ca/msb-esm/reg-eng) 核对），有 [iOS App](https://apps.apple.com/us/app/id6756553472)。网页选面值、支付宝扫码付款，约 1–2 分钟自动把卡号、有效期、CVV 发到邮箱；续充付款后 5–10 分钟内到卡，卡号不变，Google 那边不用重新绑卡。和 Google 没有官方关系，也改变不了 Google 的地区规则。

费用：开卡费 $10 + 服务费 3%（按「面值 + $10」算）；支付宝付款另加 3% 通道费；月费 $2.50（每月 1 号从卡内余额扣）；每笔扣款 $1，失败也收（失败的每卡每月最多收 3 笔）；续充 $5 + 5%（按「续充额 + $5」算）。网页预设面值 $50 起，例如 $110 面值合计 $123.60（不含支付宝 3%）。

短板也写清楚：

- Google 绑卡的验证码扣款基本过不去（见上文），只能选上传证件或直接在订阅页付；
- 不能绑 Apple ID，iPhone App 内订阅用不了，要去网页订；
- 单笔消费上限 $500，不能透支，余额不能提现转出；
- 有月费和失败手续费，不公开发卡合作方名称。

按 Pink Card 费用算，订 Google AI Pro 第一个月卡里至少留 $23.49（$19.99 + 每笔 $1 + 月费 $2.50），Ultra 5x 至少 $103.49，Ultra 20x 至少 $203.49，均不含税。

---

## 常见问题

**Q：Gemini 会员能直接用支付宝或微信付吗？**
不能。Google One 帮助中心列出的是信用卡 / 借记卡、银行账户（仅美国）、PayPal 和部分地区的 Google Play 余额。

**Q：Google AI Pro 付款被拒怎么办？**
有 OR- 代码按上文分组处理；没有代码看卡的交易记录原因。余额不够的续充后再付，别连着点。

**Q：卡上的 GOOGLE*ONE 21M、04M 是什么扣款？**
Google One 的订阅扣款。按金额对照，21M 多是 $99.99（Ultra 5x），04M 多是 $199.99（Ultra 20x），01M 多是 $19.99（AI Pro）。Google 没有公开代码含义，以 one.google.com 会员页为准。

**Q：Google 绑卡要扣 $1.95 拿验证码，一直被拒怎么办？**
这笔扣款归在游戏数字商品类目，不少发卡银行整类拒绝。能选上传证件就选它，否则直接回订阅页付款。

**Q：Gemini 订阅用虚拟卡可以吗？**
可以绑，但 Google Play 官方把虚拟信用卡列为不支持的付款方式，能否扣上由 Google 决定。按 Pink Card 卡上的记录，Google One 订阅扣款成功率 99% 以上（不算余额不够、卡信息填错和已注销的卡）。

**Q：为什么扣的美元和标价对不上？**
按当地货币标价的账号，美元卡按当天汇率折算，带零头；部分地区还加税。

---
<sub>本文由 Pink Card 团队整理维护，信息以各服务官方页面为准，欢迎提 issue 纠错。</sub>
