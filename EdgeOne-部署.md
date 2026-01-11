# 暂不可用

# 经测试，EdgeOne 边缘函数无法连接 Apple Push 服务器。

## 部署
1. [fork 本仓库](https://github.com/sylingd/bark-worker-server/fork) 到你的 GitHub 账号下

2. 到 [KV 控制台](https://console.cloud.tencent.com/edgeone/pages?tab=kv) 创建一个命名空间，名称随意。
<img width="397" height="232" alt="2026-01-11_115751" src="https://github.com/user-attachments/assets/8586c1c3-f1a0-49c2-a9b6-ba61755a0d41" />

3. 创建项目 - [导入Git仓库](https://console.cloud.tencent.com/edgeone/pages/create/git)，选择你在第一步中 fork 的仓库
<img width="468" height="245" alt="2026-01-11_132326" src="https://github.com/user-attachments/assets/f795392a-f8d6-4877-9d85-1edb9ed96f0a" />

4. 确认项目名称。构建配置不需要更改，“环境变量”中可以设置一些配置（具体配置项参考README），点击“开始部署”
<img width="695" height="449" alt="2026-01-11_132543" src="https://github.com/user-attachments/assets/79e43464-0c55-4113-99af-e17131203b12" />

5. 等待创建完成，进入设置中，绑定 KV 存储。变量名称一般为 `BARK_KV`，如果你在**第4步**中设置了 `DB_NAME`，这里需要保持一致
<img width="460" height="369" alt="2026-01-11_115812" src="https://github.com/user-attachments/assets/12e218b1-7d4e-4b66-a082-fbb83c5d8cae" />

6. 在“构建部署”中，找到最新一次部署，点击“重新部署”
<img width="1044" height="309" alt="2026-01-11_125413" src="https://github.com/user-attachments/assets/a6f31ff7-ea97-44b5-ad74-112c2658a659" />

## 测试部署

完成上述步骤后，访问 `https://你的域名/你配置的URL_PREFIX/info`。

例如，你的域名是 `example.com`
* 未配置`URL_PREFIX`，访问 `https://example.com/info`
* `URL_PREFIX` 配置为 `/bark`，访问 `https://example.com/bark/info`

当看到如下截图时，表示部署成功：

<img width="903" height="153" alt="2026-01-11_133715" src="https://github.com/user-attachments/assets/6231284d-cf9b-42fc-9121-9ec85d6f619b" />

## 如何更新
进入到你 fork 的仓库中，点击 Sync fork - Update branch，等待自动部署。

<img width="679" height="347" alt="2026-01-11_130303" src="https://github.com/user-attachments/assets/481ed58e-1fc2-4d8c-bf9d-a68e72762f1e" />

## 限制
* EdgeOne 平台限制批量推送一次不能超过64个。