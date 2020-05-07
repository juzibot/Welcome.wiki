### Wechaty Token 申请及使用文档和常见问题 

- [0.摘要](#0摘要)
- [1.Token 的功能和申请](#1Token-的功能和申请)
  - [1.1.Token 能够做什么？](#11Token-能够做什么)
  - [1.2.Token 与微信号的关系是什么？](#12token-与微信号的关系是什么)
  - [1.3.免费 Token 和付费 Token 的区别？](#13免费-Token-和付费-Token-的区别)
- [2.免费Token：参与开源激励计划](#2免费Token参与开源激励计划)
  - [2.1.流程概述](#21流程概述)
  - [2.2.填写开源激励计划申请表和项目信息](#22填写开源激励计划申请表和项目信息)
  - [2.3.通过审核后领取 15 天试用 Token ：成为开源激励计划试用开发者](#23通过审核后领取-15-天试用-Token-成为开源激励计划试用开发者)
  - [2.4.提交源代码后领取长期使用 Token ：成为开源激励计划长期参与者](#24提交源代码后领取长期使用-Token-成为开源激励计划长期参与者)
  - [2.5.在 Wechaty 社区提交博客并加入核心群：成为 Wechaty 核心参与者](#25在-Wechaty-社区提交博客并加入核心群成为-Wechaty-核心参与者)
- [3.付费Token：直接咨询商务购买](#3付费Token直接咨询商务购买)
  - [3.1.填写 Token 申请审核表](#31填写-Token-申请审核表)
  - [3.2.领取 3 天的试用 Token](#32领取-3-天的试用-Token)
  - [3.3.支付并获取长期 Token](#33支付并获取长期-Token)
- [4.更多常见问题](#4更多常见问题)
  - [4.1.如何检测微信号是否支持web版？](#41如何检测微信号是否支持web版)
  - [4.2.如果padplus每天存在掉线问题怎么办？](#42如果padplus每天存在掉线问题怎么办)
  - [4.3.确认无误后，依然存在每天掉线问题怎么办？](#43确认无误后依然存在每天掉线问题怎么办)
  - [4.4.登录地址显示为北京，数据是否经过句子互动服务器？](#44登录地址显示为北京数据是否经过句子互动服务器)
  - [4.5.登录地址显示为北京，数据是否经过句子互动服务器？](#45登录地址显示为北京数据是否经过句子互动服务器)
- [5.开发资源](#5开发资源)
  - [5.1.API文档链接：](#51API文档链接)
  - [5.2.Wechaty 项目地址](#52wechaty-项目地址)
  - [5.3.padplus项目地址（基于ipad协议）](#53padplus-项目地址基于ipad协议)
  - [5.4.macpro项目地址（基于mac协议）](#54macpro-项目地址基于mac协议)
  - [5.5.Wechaty 博客](#55Wechaty-博客)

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
#### 2.免费Token：参与开源激励计划
##### 2.1.流程概述  
1. 领取 15 天免费 Token 用于 MVP 版本开发（关键评价指标：是否填写开源激励计划申请表和项目信息）  
2. 领取长期有效 Token 用于项目长期维护（关键评价指标：是否提交开源代码的Github public repo 并在 README 中添加 Wechaty 项目标识和开源激励计划标识）
3. 进入 Wechaty 核心群并与主创团队交流（关键评价指标：是否在wechaty.github.io提交博客介绍项目情况）

##### 2.2.填写开源激励计划申请表和项目信息
为了参与开源激励计划，需要开发者分别填写两个表单，填写完成后联系Juzi BOT（微信号：botorange_yeah）或等待其主动联系均可。  
其一，直接填写： [句子互动 Wechaty Token 申请审核表 ](https://juzibot.wjx.cn/jq/55789515.aspx)。
其二，在Support Developers表格最下方，使用英文填写要申请的项目信息： [Support Developers](https://github.com/juzibot/Welcome/wiki/Support-Developers)。  
需要注意，其并非在当前 wiki 界面或直接在此页面footer处添加信息，而是在Support Developers页面内的表格中填写。  
##### 2.3.通过审核后领取 15 天试用 Token ：成为开源激励计划试用开发者
在收到开源激励计划申请表和 Github 项目信息后，Juzi BOT（微信号：botorange_yeah）将依照开源激励计划申请表中的联系方式主动联系。  
在确认开发场景目前没有完整的解决方案，需要使用 Wechaty 、且不涉及色情、赌博、暴力及其他灰色场景、并愿意将最终成品代码开源同时在Wechaty社区内撰写一篇博客后，将为开发者发放一个有效期 15 天的 Token 。  
审核将尽量在当天进行，未通过的审核将有明确说明，反之则只是在审核进度中，耐心等待即可。  
##### 2.4.提交源代码后领取长期使用 Token ：成为开源激励计划长期参与者
在提供有效期 15 天的 Token 后，我们期待开发者将 MVP （最小可行化产品）代码在 Github 中开源，并储存在一个 public repo 中。  
句子互动将其 fork 后，对应代码将被大量开发者关注，有机会扩大您的影响力。我们也将同时为您提供 1 年有效期的 Token，并在到期之后可以继续无限期续时。  
此外，开发者需要在 README 最显著位置（通常为标题旁）添加：  
```
[![Powered by Wechaty](https://img.shields.io/badge/Powered%20By-Wechaty-green.svg)](https://github.com/chatie/wechaty)
[![Wechaty开源激励计划](https://img.shields.io/badge/Wechaty-开源激励计划-green.svg)](https://github.com/juzibot/Welcome/wiki/Everything-about-Wechaty)
``` 
[![Powered by Wechaty](https://img.shields.io/badge/Powered%20By-Wechaty-green.svg)](https://github.com/chatie/wechaty)
[![Wechaty开源激励计划](https://img.shields.io/badge/Wechaty-开源激励计划-green.svg)](https://github.com/juzibot/Welcome/wiki/Everything-about-Wechaty)   
##### 2.5.在 Wechaty 社区提交博客并加入核心群：成为 Wechaty 核心参与者
在完成了MVP版本的产品后，可以将完整产品博客发布在 Wechaty 社区中。具体而言，通过Pull Requests按照之前开发者的提交格式，发布在[Wechaty Blog](https://github.com/wechaty/wechaty.github.io)中即可。  
提交博客之后，将成为 Wechaty 的核心 contributor，将被Juzi BOT（微信号：botorange_yeah）拉入 Wechaty 核心群，与 Wechaty 的开发者们进行更深度的交流沟通。
<br>
#### 3.付费Token：直接咨询商务购买
##### 3.1.填写 Token 申请审核表
请按照提示填写 [句子互动 Wechaty Token 申请审核表 ](https://juzibot.wjx.cn/jq/55789515.aspx)。
##### 3.2.领取 3 天的试用 Token
句子互动为非开源激励计划开发者亦提供 3 天有效期的免费试用，帮助开发者确认产品的可用性。
##### 3.3.支付并获取长期 Token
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
##### 4.3.确认无误后，依然存在每天掉线问题怎么办？
因为微信风控策略调整，可能会导致部分账号无理由下线。  
如果发生掉线，需要扫码重新登录，然后无操作养号一天，第一天晚上如果再次掉线，第二天再扫码登录，再养号一天，然后即可按照之前规则正常使用。  
为了降低封号风险，我们提醒各位用户，近期适度减少主动营销行为。

##### 4.4.登录地址显示为北京，数据是否经过句子互动服务器？
为了最大程度地服务开发者，句子互动的padplus协议和macpro协议均通过服务器中转数据的方式，模拟iPad和Mac登录进行处理。  
数据不可避免地经过句子互动服务器，但句子互动同时承诺保持最大程度的自律，不以任何方式访问用户数据。

##### 4.5.登录地址显示为北京，数据是否经过句子互动服务器？
为了最大程度地服务开发者，句子互动的padplus协议和macpro协议均通过服务器中转数据的方式，模拟iPad和Mac登录进行处理。  
数据不可避免地经过句子互动服务器，但句子互动同时承诺保持最大程度的自律，不以任何方式访问用户数据。


#### 5.开发资源
##### 5.1.API 文档链接
英文版：https://wechaty.js.org/
中文版：https://wechaty.js.org/v/zh/

##### 5.2.Wechaty 项目地址
https://github.com/wechaty/wechaty

##### 5.3.padplus 项目地址（基于ipad协议）
https://github.com/wechaty/wechaty-puppet-padplus
##### 5.4.macpro 项目地址（基于mac协议）
https://github.com/juzibot/wechaty-puppet-macpro

##### 5.5.Wechaty 博客
https://wechaty.github.io/  