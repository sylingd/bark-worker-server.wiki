## 使用规则引擎，设置回源

EdgeOne 边缘节点目前无法直接连接 APNs 服务，官方预计在 2026 年上半年解决该问题。

截至目前，需自行准备 APNs 服务的反代，或结合规则引擎配置回源，方式如下：

1. 准备一个域名。你可以在域名管理中添加一个新的子域名，也可以直接复用已有的子域名。
2. 打开站点加速 - 规则引擎，新建一个规则（如果是复用已有的子域名，可以在原有规则基础上修改）
    1. 设定一个前缀（可随意设置），并按照如图格式，填写至“URL path 正则匹配”和“回源 URL 重写”中。例如前缀是`apns-example-prefix`，则分别填写`^/apns-example-prefix/`和`/apns-example-prefix`
    2. “修改源站”和“Host Header”重写均填写`api.push.apple.com`
    3. 必须开启 HTTP/2 回源

<img width="613" height="725" alt="2026-01-12_160518" src="https://github.com/user-attachments/assets/c19f54a3-fe46-467d-bc39-1dc48d522f84" />

3. 访问`https://你的子域名/前缀/`，例如`https://your-domain.example.com/apns-example-prefix/`，如果提示 “MethodNotAllowed” 说明配置完成。
    1. 如果提示 550 错误，请确认开启了 HTTP/2 回源
    2. 如果提示 404 错误，请确认访问的 URL 没有填写错误且结尾有“/”
4. 按情况添加环境变量，设置`APNS_URL`为`你的子域名/前缀`，不带 HTTPS，末尾不加“/”。例如`your-domain.example.com/apns-example-prefix`
    1. 如果是新部署：在《部署》的**第四步**中，添加`APNS_URL`。
    2. 如果是已有部署：参考下方《URL 前缀功能》，设置`APNS_URL`，并重新部署。


## 部署
1. [fork 本仓库](https://github.com/sylingd/bark-worker-server/fork) 到你的 GitHub 账号下

2. 到 [KV 控制台](https://console.cloud.tencent.com/edgeone/pages?tab=kv) 创建一个命名空间，名称随意。
<img width="397" height="232" alt="2026-01-11_115751" src="https://github.com/user-attachments/assets/8586c1c3-f1a0-49c2-a9b6-ba61755a0d41" />

3. 创建项目 - [导入Git仓库](https://console.cloud.tencent.com/edgeone/pages/create/git)，选择你在**第一步**中 fork 的仓库
<img width="468" height="245" alt="2026-01-11_132326" src="https://github.com/user-attachments/assets/f795392a-f8d6-4877-9d85-1edb9ed96f0a" />

4. 确认项目名称。构建配置不需要更改，“环境变量”中可以设置一些配置（具体配置项参考README），点击“开始部署”

<img width="695" height="449" alt="2026-01-11_132543" src="https://github.com/user-attachments/assets/79e43464-0c55-4113-99af-e17131203b12" />

5. 等待创建完成，进入设置中，绑定 KV 存储。变量名称一般为 `BARK_KV`，如果你在**第四步**中设置了 `DB_NAME`，这里需要保持一致

<img width="460" height="369" alt="2026-01-11_115812" src="https://github.com/user-attachments/assets/12e218b1-7d4e-4b66-a082-fbb83c5d8cae" />

6. 在“构建部署”中，新建一次部署

<img width="382" height="174" alt="2026-01-12_001725" src="https://github.com/user-attachments/assets/03c3f032-7519-4022-a675-d6b3fab150a0" />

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

## URL 前缀功能

EdgeOne 默认为用户提供了每月 300w 请求次数额度。可以结合 URL 前缀功能，避免额度被无意义消耗。

具体步骤如下：

1. 在“项目设置”中，找到“环境变量”，点击“新增环境变量”

<img width="441" height="425" alt="2026-01-12_002247" src="https://github.com/user-attachments/assets/559ececc-0b8c-4f0c-9389-7df556fb3a83" />

2. 配置你的前缀。前缀需要以“/”开头，结尾不含“/”。例如`/your-prefix`

<img width="645" height="166" alt="20260112" src="https://github.com/user-attachments/assets/2cdd6d4b-8bd4-4db3-a702-6e93149416bc" />

3. 在“构建部署”中，新建一次部署

<img width="382" height="174" alt="2026-01-12_001725" src="https://github.com/user-attachments/assets/03c3f032-7519-4022-a675-d6b3fab150a0" />

**注意** 在 App 中添加服务器时，末尾不要加“/”。例如 `https://bark.example.com/your-prefix`

## 限制
* EdgeOne 平台限制批量推送一次不能超过64个。