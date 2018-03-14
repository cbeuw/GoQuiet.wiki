1. 下载并解压最新版本的 [Shadowsocks Windows 客户端](https://github.com/shadowsocks/shadowsocks-windows/releases/)。

2. 下载最新版本的 [GoQuiet Windows 客户端](https://github.com/cbeuw/GoQuiet/releases/)。

3. 建立与服务器内容相对应的 `gqclient.json` （这里使用者在自己拥有的go.bbuck.bid上建立了一个网站服务器，因此`ServerName`填的是go.bbuck.bid。但这不是必须的）

![Example of gqclient.json file](https://user-images.githubusercontent.com/7034308/37244688-b65501ce-2484-11e8-9a26-7e8fe6d95d05.png)

4. 打开Shadowsocks，根据服务器端的Shadowsocks设置填入相关参数，在插件中填到gq-client.exe的路径，在插件选项里填到`gqclient.json`的路径。

![Example of Shadowsocks configuration on client](https://user-images.githubusercontent.com/7034308/37244707-ef1cf3ae-2484-11e8-9493-bbfd6084da8d.png)

5. 将系统或浏览器代理地址设置为127.0.0.1端口1080