使用wechaty开发每日一句英语，每日毒鸡汤，每日师兄语录

产品网址：https://www.sxbbt.net/

产品联系人微信号：sxbbtkf 

采用方案node

const { Wechaty } = require('wechaty')

Wechaty.instance() // Singleton
.on('scan', (url, code) => console.log(`Scan QR Code to login: ${code}\n${url}`))
.on('login',       user => console.log(`User ${user} logined`))
.on('message',  message => console.log(`Message: ${message}`))
.init()