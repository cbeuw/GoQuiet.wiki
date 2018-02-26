GoQuiet是一个shadowsocks的混淆插件，原理为模拟TLS通讯并将服务器伪装成一个正常的网站服务器
## 用法
**请更改密码**

服务器端：`go build .../GoQuiet/gqserver/gq-server/`

`ss-server -c <path-to-ss-config> --plugin <path-to-gq-server-binary> --plugin-opts "<path-to-gqserver.conf>"`

客户端：`go build .../GoQuiet/gqserver/gq-client/`

`ss-local -c <path-to-ss-config> --plugin <path-to-gq-client-binary> --plugin-opts "<path-to-gqclient.conf>"`

如果使用Windows版shadosocks，请将插件设置为gq-client.exe的路径，插件参数设置为gqclient.conf的路径
编译好的可执行文件会在近期发布