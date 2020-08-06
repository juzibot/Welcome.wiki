此文档为添加Wechaty开源框架的运营机器人 JuziBot 的流程。


如果你是JuziBot的老用户，请直接阅读[老用户指南](https://github.com/juzibot/Welcome/wiki/JuziBot:-Hey-You%EF%BC%81#2-juzibot%E7%9A%84%E8%80%81%E7%94%A8%E6%88%B7)


除了一些常见问题的自动回复，拉群等功能，运营人员也会在每天的17:00-19:00间，人工审核开源激励计划的申请，发放token。


期待着与你一起做出好玩、有用的聊天机器人。

### 基础话术

#### 添加欢迎语-1
你好！这里是Wechaty开源框架的运营机器人。
我们提供一整套微信机器人的解决方案，帮助你用最短6行代码就能快速部署你自己的微信机器人。

通过更换Token（切换不同底层协议的令牌），可以实现用电脑端模拟 Web 、iPad、Mac 登录微信并自动收发消息的效果。

#### 添加欢迎语-2

基于微信 Web 端的微信机器人我们已在 Github 全部开源，Web协议不能使用则需要申请其他协议Token。

请务必反复阅读我们的Wiki，Wechaty 的 API 中英文文档、各个项目链接、多个协议的使用说明、Web协议不能使用情况下如何申请其他协议Token等内容均在其中：https://github.com/juzibot/Welcome/wiki/Everything-about-Wechaty

回复【Wechaty】进入我们的 Wechaty 开发者社群。

回复【开源】进入开源激励计划2.0审核流程，我们将为Wechaty社区的Contributor提供长期可用的免费Token。

回复【付费】进入购买流程。

回复【老用户】进入快捷续费或核心开发者延长Token使用时间流程。

#### 老用户

很高兴能再次为你提供服务。

如果你是【之前购买过 Token 的老用户】，请尽可能多地提供姓名、手机号、公司名、完整Token字符串等信息，帮助我们尽快查找到你的数据；以及介绍你的购买需求，我们将最快地为你提供对应 Token。

如果你是【开源激励计划覆盖的开发者】，请尽可能多地提供姓名、手机号、公司名、完整Token字符串、博客地址或为Wechaty社区做出的贡献等信息，帮助我们尽快查找到你的数据；我们将最快地为你提供 Token 时长。

#### 开源

出于开发成本、服务器成本、运维成本的考虑，Wechaty 非 Web 版 Token 需要付费使用，可以保证长期稳定使用，价格为200元/月/Token。

Wechaty 同时推出【开源激励计划2.0】，如果开发者能够为Wechaty社区贡献代码成为Contributor，我们愿意长期提供免费 Token 供开发者使用。

具体而言，Wechaty 开放了多场景、多平台、多语言、多功能四个核心命题，欢迎开发者通过撰写一篇博客、封装一个插件等方式成为Wechaty社区的Contribuor。

如果你愿意为Wechaty社区贡献代码，请完整填写表单，并列出你想要进行的开发项目和关键成果，我们将在每天17:00进行当天申请的审核，如果你在19:00后依然没有收到我们的审核通知，请再次发送申请或提问。

如果你觉得精力有限，可以直接回复【付费】进入直接购买 Token 流程。

[Wechaty开源激励计划2.0申请表](https://juzibot.wjx.cn/jq/80103105.aspx)

#### 付费

请直接添加Juzi BOT了解详情。

#### 5. Wechaty 提供的功能

目前，Wechaty提供：

收发文本、收发个人名片、收发图文链接、收发图片、收发文件、收发视频、接收语音消息；
转发文本、转发图片、转发图文链接、转发视频、转发文件；创建群聊、设置群公告、获取群公告、群二维码、拉人进群、踢人出群、改群名称、@群成员、群列表、群成员列表；
修改备注、添加好友、自动通过好友、好友列表等功能。

未在上文列出的功能通常意味着不能实现（如朋友圈相关功能），但不排除尽快实现的可能。

完整英文文档请见：https://docs.chatie.io/


#### 6. 开源激励计划申请成功
##### 6.1. 人工审核通过

已收到你的开源激励计划Token申请，非常感谢您的申请，期待着与你一起做出好玩、有用的聊天机器人。

依照你所提交的任务详情，我们将为你提供15天有效期的试用 Token，以支持你提交 MVP 代码并成为 Wechaty Contributor。


### 账号及登录常见问题

#### Token能做什么？
Token 是 Wechaty 的 Puppet 和云服务对接时的授权信息。 在设置了 Token 后，每个 Token 将可以使得一个微信号以 iPad、Windows 或 Mac 登录的方式进行登录，避免了既有网页端登录受限的问题。

#### Token 与微信号的关系是什么？
每个 Token 可以使得一个微信号登录，如果希望多个号同时登录，需要获取多个 Token 。 但 Token 不与微信号绑定，即可以多个号不同时段轮流使用一个 Token 进行登录。

#### 免费 Token 和付费 Token 的区别？
免费 Token 与付费 Token 完全相同，仅仅来源方式不同。 免费 Token 基于开源激励计划申请得到，详见https://github.com/juzibot/Welcome/wiki/Everything-about-Wechaty；付费 Token 为直接按月支付云服务费用，可以添加Juzibot（微信号：juzibot）。

#### 如何申请 Token？
领取 15 天免费 Token 用于 MVP 版本开发（关键评价指标：是否填写开源激励计划申请表和项目信息）

https://github.com/wechaty/wechaty/wiki/Wechaty-Developer-Program

领取长期有效 Token 并成为 Wechaty Contributor （关键评价指标：是否为 Wechaty 社区贡献代码）

也可以微信搜索：juzibot 添加好友申请token.

#### 如果padplus每天存在掉线问题怎么办？
1. 先检查padplus版本，若版本低于0.3.0请更新。
2. 检查是否指定了name属性。
3. 观察掉线设备号，看看是否有发生变化，可以通过退出后再次登录，反复两到三次来观察。

```
npm install wechaty@latest   
npm install wechaty-puppet-padplus@latest
```

#### 登录地址显示为北京，数据是否经过句子互动服务器？
为了最大程度地服务开发者，句子互动的padplus协议和macpro协议均通过服务器中转数据的方式，模拟iPad和Mac登录进行处理。  
数据不可避免地经过句子互动服务器，但句子互动同时承诺保持最大程度的自律，不以任何方式访问用户数据。


### 微信风控相关问题

#### 如何检测微信号是否支持web版？
1. 打开官方微信web版：https://wx.qq.com/
2. 扫码看能否成功登录微信官方web版
3. 如果可以，则可以通过基于web协议的第三方工具、原生Wechaty登录微信。
4. 如果不行，则需要按照上文流程申请 Token，使用其他协议登录。

#### 提示“为了你的帐号安全，此微信号不能登录网页微信”怎么回事？
从2017年6月下旬开始，使用基于web版微信接入方案存在大概率的被限制登陆的可能性。 主要表现为：无法登陆Web 微信，但不影响手机等其他平台。 验证是否被限制登陆： https://wx.qq.com 上扫码查看是否能登陆。 更多内容详见：  

https://github.com/wechaty/wechaty/issues/603  

#### 每天可以添加多少好友？
根据微信号权重的不同，每个号有所差异：

每日被动通过好友数，建议不要超过200人；
每日主动添加好友数，建议不超过30个人。

#### 依然存在每天掉线问题怎么办？
因为微信风控策略调整，可能会导致部分账号无理由下线。  
如果发生掉线，需要扫码重新登录，然后无操作养号一天，第一天晚上如果再次掉线，第二天再扫码登录，再养号一天，然后即可按照之前规则正常使用。  
为了降低封号风险，我们提醒各位用户，近期适度减少主动营销行为。

### 开发常见问题

#### 如何跑起来Demo？
Please follow the wechaty-getting-started repo at https://github.com/wechaty/wechaty-getting-started which can help you onboard in minutes.

#### 如何用python跑起来？
Please follow the python-wechaty-getting-started repo at https://github.com/wechaty/pythotn-wechaty-getting-started which can help you onboard in minutes.

#### 如何进行插件开发？
Please follow the python-wechaty-plugin-contrib repo at https://github.com/wechaty/python-wechaty-plugin-contrib which can help you onboard in minutes.

