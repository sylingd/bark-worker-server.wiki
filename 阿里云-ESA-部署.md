## 部署

1. [fork 本仓库](https://github.com/sylingd/bark-worker-server/fork) 到你的 GitHub 账号下

2. 进入 [KV 存储](https://esa.console.aliyun.com/edge/storage/resource)，创建一个命名空间，名称随意（记下来，后面要用上）
<img width="481" height="362" alt="2026-01-11_125814" src="https://github.com/user-attachments/assets/261a4241-7293-4066-af51-6089ca7b3840" />

3. [创建 Pages](https://esa.console.aliyun.com/edge/pages/creation) 项目，选择你在第一步中 fork 的仓库，点击下一步。
<img width="898" height="402" alt="2026-01-11_125921" src="https://github.com/user-attachments/assets/61068f0a-efd8-47a5-a4ce-ce54e382f8a9" />

4. 其他配置保持不变。在“环境变量”中添加`DB_NAME`，内容为第二步中你创建的命名空间名称。其他环境变量可以按需添加。
<img width="1822" height="849" alt="2026-01-11_000508" src="https://github.com/user-attachments/assets/e6d251b0-96af-48c6-80d7-aca2e9dc0a3a" />

5. 完成部署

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

ESA 限制批量推送一次不能超过 4 个。