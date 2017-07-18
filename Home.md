

日常更新维护 电脑用户使用前 不管你是电信/联通/移动 先ping一下hosts对应的IP
比如：
> ping 37.187.125.45

![ping-test](http://storage1.imgchr.com/khogH.png)

确定ping通过后 电脑用户重开下软件确保 IP和域名 和修改的一样了 

手机用户可以在sync设置里点击切换一下网络数据的开关(wifi最后为关 数据4G最后为开)虽然wifi下 开也不影响 但避免异常使用还是关吧
![sync数据开关](http://storage1.imgchr.com/khTvd.png)

如果地方运营商ping不通或者IP对应不是 请进Q群591317636反馈

继续往下 如果ping通过了 但是还是无法使用 请在游览器里面输入 > http://config.getsync.com/sync.conf

内容：

`{`
  `"trackers" :`
  `[`
    `{"addr" : "37.187.125.45:4001"},`
    `{"addr" : "178.62.223.83:4001"}`
  `],`
  `"relays" :`
  `[`
    `{"addr" : "37.187.125.45:3000"},`
    `{"addr" : "37.187.125.45:3001"},`
    `{"addr" : "178.62.223.83:3000"},`
    `{"addr" : "178.62.223.83:3001"}`
  `],`
  `"mobile_push_proxies" :`
  `[`
    `{"addr" : "54.235.182.157:3000"}`
  `]`
`}`

如果游览器输入后下载或者查看到的conf文件配置和上面不同 需要清除游览器缓存后 再刷新页面 最后开软件

清除DNS缓存的方法可以用[CCleaner【CC清理】](http://rj.baidu.com/soft/detail/10179.html)但要注意在[清洁器]中勾选 DNS缓存 项目 确保游览器关闭后 分析扫描 运行清洁

或 运行 输入cmd 打开命令行 输入以下命令`ipconfig/flushdns` 确定提示“已成功刷新 DNS 解析缓存。”前提还是关闭游览器

最简单的清除就是游览器自带的
![清除游览器DNS缓存1](http://storage1.imgchr.com/khHKA.png)
![清除游览器DNS缓存2](http://storage1.imgchr.com/khbDI.png)