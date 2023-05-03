#### 仓库配置

关于`webhook`：可以理解为Github仓库的触发器，根据操作事件触发接口回调。

目前组件捕获的路径为`${context-path}/github/webhook`，Payload URL请酌情填写。

还需要注意配置的Content-type为`application/json`。

![webhook](https://s2.loli.net/2023/03/18/ZANFKubod4XpgTj.png)

#### token

2021年08月13日，Github将Git的用户名密码的认证方式被移除，只能通过个人访问码的方式进行认证。

在Github上创建访问码，步骤如下：

- 点击 [settings] 
- 点击 [developer settings]
- 找到 [tokens(classic)]
- 根据需要配置生成token