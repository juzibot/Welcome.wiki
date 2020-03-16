### Wechaty Token 申请及使用文档和常见问题 

- [Wechaty Token 申请及使用文档和常见问题](#wechaty-token-------------)
  * [0.摘要](#0--)
  * [1.Token 的功能和申请](#1token-------)
    + [1.1.Token 能够做什么？](#11token-------)
    + [1.2.Token 与微信号的关系是什么？](#12token------------)
    + [1.3.免费 Token 和付费 Token 的区别？](#13---token-----token-----)
  * [2.如何申请免费Token](#2------token)
    + [2.1.填写 Token 申请审核表](#21---token------)
    + [2.2.在 Github 填写项目信息](#22--github-------)
    + [2.3.等待审核并接收试用 Token](#23----------token)
    + [2.4.在 Github 开源 MVP 代码](#24--github----mvp---)
    + [2.5.在 Wechaty 社区中撰写博客](#25--wechaty--------)
  * [3.如何申请付费Token](#3------token)
    + [3.1.填写 Token 申请审核表](#31---token------)
    + [3.2.等待审核、支付对应金额并接收 Token](#32---------------token)
  * [4.更多常见问题](#4------)
    + [4.1.如何检测微信号是否支持web版？](#41-----------web--)
    + [4.2.如果padplus每天存在掉线问题怎么办？](#42--padplus------------)
  * [5.开发资源](#5----)
    + [5.1.API文档链接：](#51api-----)
    + [5.2.wechaty项目地址：](#52wechaty-----)
    + [5.3.padplus项目地址（基于ipad协议）](#53padplus-------ipad---)
    + [5.4.macpro项目地址（基于mac协议）](#54macpro-------mac---)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>



#### 0.摘要
本文档将包括：Wechaty 的 API 中英文文档、各个项目链接、多个协议的使用说明、Web协议不能使用情况下如何申请其他协议Token等内容。
本文档将定期更新，提问之前请按照目录，筛选阅读，如果其不能解决你的问题，可以在Wechaty Developers' Home 开发者社群提问，或直接与 Juzi BOT（微信号：botorange_yeah）进行沟通。

#### 1.Token 的功能和申请
##### 1.1.Token 能够做什么？
Token 是 Wechaty 开放源代码项目中，所设计和支持的一种认证技术，是句子互动公司基于 Wechaty 的 Puppet 实现插件对云服务 API 的授权账号。
在设置 Token 后，每个 Token 将可以使得一个微信号以 iPad 或 Mac 登录的方式进行登录，避免了既有网页端登录受限的问题。
##### 1.2.Token 与微信号的关系是什么？
每个 Token 可以使得一个微信号登录，如果希望多个号同时登录，需要获取多个 Token 。
但 Token 不与微信号绑定，即可以多个号不同时段轮流使用一个 Token 进行登录。
##### 1.3.免费 Token 和付费 Token 的区别？
免费 Token 与付费 Token 完全相同，仅仅来源方式不同。
免费 Token 基于开源激励计划申请得到，详见下文「2.如何申请免费 Token」；付费 Token 为直接按月支付云服务费用，详见下文「3.如何申请付费 Token」。
<br>
#### 2.如何申请免费Token
##### 2.1.填写 Token 申请审核表
请按照提示填写 [句子互动 Wechaty Token 申请审核表 ](https://juzibot.wjx.cn/jq/55789515.aspx)。
##### 2.2.在 Github 填写项目信息
请在Support Developers表格最下方，使用英文填写你要申请的项目信息。 [Support Developers](https://github.com/juzibot/Welcome/wiki/Support-Developers)。
如果审核通过，信息将被保留，其他开发者将有机会看到你的项目，并因此与你建立联系；如果审核没有通过，信息将被我们删除。
##### 2.3.等待审核并接收试用 Token
在收到开源激励计划申请表和 Github 项目信息后，Juzi BOT（微信号：botorange_yeah）将依照开源激励计划申请表中的联系方式主动联系您。
在确认您的开发场景目前没有完整的解决方案，需要使用 Wechaty 、且不涉及色情、赌博、暴力及其他灰色场景、并愿意将最终成品代码开源同时在Wechaty社区内撰写一篇博客后，将为您发放一个有效期 15 天的 Token 。
##### 2.4.在 Github 开源 MVP 代码
在提供有效期 15 天的 Token 后，我们期待开发者将 MVP （最小可行化产品）代码在 Github 中开源，并储存在一个 public repo 中。
句子互动将其 fork 后，对应代码将被大量开发者关注，有机会扩大您的影响力。我们也将同时为您提供 1 年有效期的 Token，并在到期之后可以继续无限期续时。
##### 2.5.在 Wechaty 社区中撰写博客
在完成了MVP版本的产品后，我们将邀请您撰写完整产品博客，并按照说明，通过Pull Requests发布在[Wechaty Blog](https://github.com/Chatie/blog)中。
<br>
#### 3.如何申请付费Token
##### 3.1.填写 Token 申请审核表
请按照提示填写 [句子互动 Wechaty Token 申请审核表 ](https://juzibot.wjx.cn/jq/55789515.aspx)。
##### 3.2.等待审核、支付对应金额并接收 Token
支付相关政策信息，请在 Juzi BOT（微信号：botorange_yeah）进行审核后，直接与 Juzi BOT 进行对接，本文将不做具体说明。
<br>
#### 4.更多常见问题

##### 4.1.如何检测微信号是否支持web版？

1. 打开官方微信web版：https://wx.qq.com/
2. 扫码看能否成功登录微信官方web版
3. 如果可以，则可以通过基于web协议的第三方工具、原生Wechaty登录微信。
4. 如果不行，则需要按照上文流程申请 Token，使用其他协议登录。

##### 4.2.如果padplus每天存在掉线问题怎么办？
1. 先检查padplus版本，若版本低于0.3.0请更新。
2. 检查是否指定了name属性。
3. 观察掉线设备号，看看是否有发生变化，可以通过退出后再次登录，反复两到三次来观察。

```
npm install wechaty@latest   
npm install wechaty-puppet-padplus@latest
```


#### 5.开发资源
##### 5.1.API文档链接：
英文版：https://wechaty.js.org/
中文版：https://wechaty.js.org/v/zh/

##### 5.2.wechaty项目地址：
https://github.com/wechaty/wechaty

##### 5.3.padplus项目地址（基于ipad协议）
https://github.com/wechaty/wechaty-puppet-padplus
##### 5.4.macpro项目地址（基于mac协议）
https://github.com/juzibot/wechaty-puppet-macpro
