## 部署

1. 点击[这里](https://deploy.workers.cloudflare.com/?url=https%3A%2F%2Fgithub.com%2Fsylingd%2Fbark-worker-server)跳转Cloudflare。创建一个 KV 命名空间，或选择已有的。其他配置保持不变。
<img width="547" height="945" alt="1" src="https://github.com/user-attachments/assets/4164709c-2ac7-4341-a52e-4b5e305bc23d" />

2. 创建完成后，可以到设置 - 变量和机密，添加配置项
<img width="524" height="483" alt="2" src="https://github.com/user-attachments/assets/5410c2f2-0219-4027-bec2-0cfff50edc78" />

## URL 前缀功能

Cloudflare Workers 默认为用户提供了每账号每天 10w 请求次数额度。可以结合 URL 前缀功能，避免额度被无意义消耗。具体步骤如下：

1. 在《部署》章节的步骤二，设置 - 变量和机密中，添加`URL_PREFIX`，配置为一个特殊前缀。前缀需要以“/”开头，结尾不含“/”。例如`/your-prefix`

<img width="264" height="213" alt="2026-01-11_203832" src="https://github.com/user-attachments/assets/5d4fd7a5-500b-4b48-a8e5-c52845bb8782" />

2. 在域 - 你的域名 - Workers 路由中，添加一个 HTTP 路由。

<img width="632" height="339" alt="2026-01-11_204227" src="https://github.com/user-attachments/assets/a3cdcb41-7901-49ac-b5bc-dba950486f55" />

3. 填写 `你的域名/URL前缀/*`，例如 `bark.example.com/your-prefix/*`

<img width="319" height="146" alt="2026-01-11_204324" src="https://github.com/user-attachments/assets/b37b6c46-06af-4281-b094-693e9824e2bb" />

4. 在 DNS - 记录中，为刚才设置的域名添加一条记录，可以指向自己的服务器。没有服务器可以随意填写，例如`example.com`。**注意“代理状态”必须是“已开启”**

<img width="750" height="77" alt="2026-01-11_204622" src="https://github.com/user-attachments/assets/c03cfe09-d60b-425f-809d-5fa4e94e5980" />


## 限制

Cloudflare Workers 平台限制批量推送一次不能超过 50 个。
