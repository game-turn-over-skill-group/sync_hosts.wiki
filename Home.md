

日常更新维护 电脑用户使用前 不管你是电信/联通/移动 先 [ping](http://jingyan.baidu.com/article/15622f247c4c04fdfdbea56c.html) 一下hosts对应的IP

比如：
> ping 37.187.125.45

![ping-test](http://storage1.imgchr.com/khogH.png)

确定ping通过后 电脑用户重开下软件确保 IP和域名 和修改的一样了 

手机用户可以在sync设置里点击切换一下网络数据的开关(wifi最后为关 数据4G最后为开)虽然wifi下 开也不影响 但避免异常使用还是关吧
![sync数据开关](http://storage1.imgchr.com/khTvd.png)

如果地方运营商ping不通 请进Q群591317636反馈    如果IP不对说明hosts没改对 或 未知错误 请 [反馈](https://jq.qq.com/?_wv=1027&k=4C7cqCJ)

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

或 运行 输入cmd 打开命令行 输入以下命令`ipconfig/flushdns` 确定提示[“已成功刷新 DNS 解析缓存。”](http://jingyan.baidu.com/article/77b8dc7fcf466d6174eab600.html)前提还是关闭游览器

最简单的清除就是[游览器](http://jingyan.baidu.com/article/4dc4084882d2bec8d946f1c3.html)自带的
![清除游览器DNS缓存1](http://storage1.imgchr.com/khHKA.png)
![清除游览器DNS缓存2](http://storage1.imgchr.com/khbDI.png)

清除缓存后 刷新再进 [2.4.x版本[点击]](http://config.getsync.com/sync.conf)   [2.5.x版本[点击]](http://config.resilio.com/sync.conf) conf 配置也对了 但是还是 用户为0 或者提示 无法连接中续服务器

那我们就要开始 下一步检测 “端口开放检测” ：[端口扫描](http://www.atool.org/port_scanner.php)、 [telnet端口检测](http://jingyan.baidu.com/article/425e69e6ba8dc4be15fc1695.html)

在cmd输入： `telnet 37.187.125.45 4001`
       格式： `telnet IP 端口`

图1：![正在连接](http://storage1.imgchr.com/khqbt.png)

如图1所视 是正在连接的状态 下面并没有任何东西 表示连接成功 

图2：![连接中断或关闭结束](http://storage1.imgchr.com/khOVP.png)

如图2所看到 的英文提示 > Connection closed by foreign host. 则表示连接关闭或测试结束

如果输入命令后 马上看到英文提示 说明连接被服务器拒绝关闭 或 未知因素断开了 那说明没有成功

正常成功如第一个图 会等待大约10秒以上 这样最后才到英文的关闭 这是正常的 立马提示英文说明端口连接没有成功

要么远程IP的端口没有开放 或者遭到拒绝 目前正常服务器国内已经被GFW拦截掉2台了

已知被拦截的有

> 173.244.217.42:4000
> 173.244.209.150:3000
> 173.244.209.150:3001

官方的conf配置中会看到 上面的这些IP和端口 目前hosts修改的conf是我们自己搭建的tracker服务器做转发过去的

国内无法连接只好用服务器做中转  正常是：我们→官方服务器  现在是：我们→自建→官方服务器

另外端口没有开放提示-英文 ：“> telnet: Unable to connect to remote host: Connection refused”

由于本文 [再大力](http://my.tv.sohu.com/us/63315390/63478677.shtml) 的用到 [百度搜索引擎](https://www.baidu.com/) [百度一下~你就知道](https://zhidao.baidu.com/) [百度百科](https://baike.baidu.com/) 等 特别鸣谢[百度](http://weibo.com/baiduguanfang)一直以来为中国网名做出的贡献！~