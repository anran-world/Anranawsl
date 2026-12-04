> 中文译本；[英文原文](https://github.com/ripienaar/free-for-dev/blob/master/README.md)。免费额度与服务条款按原文翻译，未独立核实，请以各服务官网为准。
>
> 翻译时间：2026-12-03

<a id="free-fordev"></a>
# free-for.dev

开发者和开源作者如今有许多提供免费套餐的服务，但要找到所有服务并作出明智的选择，需要花费时间。

这是一个提供免费开发者套餐的软件（SaaS、PaaS、IaaS 等）及其他服务清单。

本清单的范围仅限于基础设施开发者（系统管理员、DevOps 从业者等）可能会觉得有用的内容。我们喜欢所有免费服务，但最好保持主题相关。有时界限并不明确，因此本清单带有主观判断；如果我没有接受你的贡献，请不要介意。

本清单汇集了 1600 多人提交的 Pull Requests、评审、想法和工作成果。你也可以通过向 [Pull Requests](https://github.com/ripienaar/free-for-dev) 提交内容，帮助添加更多服务，或移除服务内容已变更或已停止的条目。

[![追踪 Awesome List](https://www.trackawesomelist.com/badge.svg)](https://www.trackawesomelist.com/ripienaar/free-for-dev)

**注意**：本清单仅收录即服务（as-a-Service）产品，不包括自托管软件。要符合收录条件，服务必须提供免费套餐，而不只是免费试用。如果免费套餐按时间分段，则其有效期必须至少为一年。我们也会从安全角度考虑免费套餐，因此支持 SSO 没问题，但我不会接受将 TLS 限制在付费套餐中的服务。

<a id="table-of-contents"></a>
# 目录


  * [主要云服务提供商的永久免费额度](#major-cloud-providers)
  * [云管理解决方案](#cloud-management-solutions)
  * [分析、事件和统计](#analytics-events-and-statistics)
  * [API、数据和 ML](#apis-data-and-ml)
  * [制品仓库](#artifact-repos)
  * [BaaS](#baas)
  * [低代码平台](#low-code-platform)
  * [CDN 和防护](#cdn-and-protection)
  * [CI 和 CD](#ci-and-cd)
  * [CMS](#cms)
  * [代码生成](#code-generation)
  * [代码质量](#code-quality)
  * [代码搜索和浏览](#code-search-and-browsing)
  * [崩溃和异常处理](#crash-and-exception-handling)
  * [地图数据可视化](#data-visualization-on-maps)
  * [托管数据服务](#managed-data-services)
  * [设计和 UI](#design-and-ui)
  * [开发者博客网站](#dev-blogging-sites)
  * [DNS](#dns)
  * [Docker 相关](#docker-related)
  * [域名](#domain)
  * [教育和职业发展](#education-and-career-development)
  * [电子邮件](#email)
  * [功能开关管理平台](#feature-toggles-management-platforms)
  * [字体](#font)
  * [表单](#forms)
  * [生成式 AI](#generative-ai)
  * [IaaS](#iaas)
  * [IDE 和代码编辑](#ide-and-code-editing)
  * [国际手机号码验证 API 和 SDK](#international-mobile-number-verification-api-and-sdk)
  * [问题跟踪和项目管理](#issue-tracking-and-project-management)
  * [日志管理](#log-management)
  * [移动应用分发和反馈](#mobile-app-distribution-and-feedback)
  * [管理系统](#management-system)
  * [消息传递和流处理](#messaging-and-streaming)
  * [杂项](#miscellaneous)
  * [监控](#monitoring)
  * [PaaS](#paas)
  * [软件包构建系统](#package-build-system)
  * [支付和计费集成](#payment-and-billing-integration)
  * [隐私管理](#privacy-management)
  * [截图 API](#screenshot-apis)
  * [Flutter 相关及无需 Mac 构建 iOS 应用](#flutter-related-and-building-ios-apps-without-mac)
  * [搜索](#search)
  * [安全和 PKI](#security-and-pki)
  * [身份验证、授权和用户管理](#authentication-authorization-and-user-management)
  * [源代码仓库](#source-code-repos)
  * [存储和媒体处理](#storage-and-media-processing)
  * [隧道、WebRTC、Web Socket 服务器和其他路由器](#tunneling-webrtc-web-socket-servers-and-other-routers)
  * [测试](#testing)
  * [团队和协作工具](#tools-for-teams-and-collaboration)
  * [翻译管理](#translation-management)
  * [访客会话录制](#visitor-session-recording)
  * [Web 托管](#web-hosting)
  * [评论平台](#commenting-platforms)
  * [远程桌面工具](#remote-desktop-tools)
  * [其他免费资源](#other-free-resources)

<a id="major-cloud-providers"></a>
## 主要云服务提供商

  * [Google Cloud Platform](https://cloud.google.com)
    * [App Engine](https://cloud.google.com/appengine) - 每天 28 小时前端实例运行时间、9 小时后端实例运行时间
    * [Cloud Firestore](https://cloud.google.com/firestore) - 1GB 存储、每天 50,000 次读取、20,000 次写入、20,000 次删除
    * [Compute Engine](https://cloud.google.com/compute) - 1 个不可抢占的 e2-micro、30GB HDD、5GB 快照存储（仅限特定区域）、每月 1 GB 从北美到所有区域目的地（不包括中国和澳大利亚）的网络出口流量
    * [Cloud Storage](https://cloud.google.com/storage) - 5GB、1GB 网络出口流量
    * [Cloud Shell](https://cloud.google.com/shell) - 基于 Web 的 Linux Shell/主要 IDE，提供 5GB 持久存储。每周限时 60 小时
    * [Cloud Pub/Sub](https://cloud.google.com/pubsub) - 每月 10GB 消息
    * [Cloud Functions](https://cloud.google.com/functions) - 每月 2 百万次调用（包括后台调用和 HTTP 调用）
    * [Cloud Run](https://cloud.google.com/run) - 每月 2 百万次请求、360,000 GB-秒内存、180,000 vCPU-秒计算时间、每月 1 GB 从北美出口的网络流量
    * [Google Kubernetes Engine](https://cloud.google.com/kubernetes-engine) - 一个可用区集群免收集群管理费。每个用户节点按标准 Compute Engine 价格收费
    * [BigQuery](https://cloud.google.com/bigquery) - 每月 1 TB 查询量，每月 10 GB 存储
    * [Cloud Build](https://cloud.google.com/build) - 每天 120 分钟构建时间
    * [Google Colab](https://colab.research.google.com/) - 免费的 Jupyter Notebooks 开发环境。
    * [Kaggle](https://www.kaggle.com/) - 提供 4 个 CPU 核心和 30 GB RAM 的 Jupyter Notebooks 计算环境，每周使用时长不限。通过手机号码验证后，可免费添加 1 个 Nvidia Tesla P100 GPU 或 2 个 Nvidia Tesla T4 GPU，每周限用 30 GPU 小时。通过身份验证后，可免费使用 1 个 TPU v3-8，配备 96 个 CPU 核心和 330 GB RAM，每周限用 20 小时。更多详情请查看 [技术规格](https://www.kaggle.com/docs/notebooks#technical-specifications)。
    * [ChromeRemoteDesktop](https://remotedesktop.google.com/) - 免费远程桌面应用，设备数量实际上不受限制。该服务由 Google 所有，因此需要 Google 账号。
    * [Google AI Studio](https://aistudio.google.com/) - 免费使用 Gemini 3.5 Flash、Gemini 3 Flash 和 Gemma 4 模型。Flash 免费套餐每分钟 5 次请求、每天 20 次请求，每分钟输入令牌数为 250k。Gemma 4 免费套餐每分钟 30 次请求、每天 14.4k 次请求，但每分钟输入令牌数仅为 16k。
    * 完整详细清单 - https://cloud.google.com/free

  * [Amazon Web Services](https://aws.amazon.com)
    * [CloudFront](https://aws.amazon.com/cloudfront/) - 每月 1TB 出口流量、10M 次 HTTP 请求、2 百万次 Function 调用
    * [CloudWatch](https://aws.amazon.com/cloudwatch/) - 10 个自定义指标和警报、1 百万次 API 请求、5GB 日志摄取量和 5GB 日志归档量
    * [CodeBuild](https://aws.amazon.com/codebuild/) - 每月 100 分钟构建时间
    * [CodeCommit](https://aws.amazon.com/codecommit/) - 5 个活跃用户、每个账号 5k 个仓库、每月 50GB 存储和 10K 次请求
    * [CodePipeline](https://aws.amazon.com/codepipeline/) - 每月 1 条活跃流水线
    * [DynamoDB](https://aws.amazon.com/dynamodb/) - 25GB NoSQL DB
    * [Lambda](https://aws.amazon.com/lambda/) - 每月 1 百万次请求
    * [SNS](https://aws.amazon.com/sns/) - 每月 1 百万次发布
    * [SES](https://aws.amazon.com/ses/) - 每月 3.000 封邮件（6 个月）
    * [SQS](https://aws.amazon.com/sqs/) - 1 百万次消息队列请求
    * 完整详细清单 - https://aws.amazon.com/free/

  * [Microsoft Azure](https://azure.microsoft.com)
    * [App Service](https://azure.microsoft.com/services/app-service/) - 10 个 Web、移动或 API 应用（每天 60 CPU 分钟）
    * [Functions](https://azure.microsoft.com/services/functions/) - 每月 1 百万次请求
    * [DevTest Labs](https://azure.microsoft.com/services/devtest-lab/) - 快速、轻松地创建精简的开发测试环境
    * [Active Directory](https://azure.microsoft.com/services/active-directory/) - 500,000 个对象
    * [Active Directory B2C](https://azure.microsoft.com/services/active-directory/external-identities/b2c/) - 每月存储 50,000 个用户
    * [Azure DevOps](https://azure.microsoft.com/services/devops/) - 5 个活跃用户、无限量私有 Git 仓库
    * [Azure Pipelines](https://azure.microsoft.com/services/devops/pipelines/) - 1 个免费作业，每个作业限时 60 分钟；Linux、macOS 和 Windows 每月共 1800 分钟
    * [Microsoft IoT Hub](https://azure.microsoft.com/services/iot-hub/) - 每天 8,000 条消息
    * [Load Balancer](https://azure.microsoft.com/services/load-balancer/) - 750 小时、15GB 数据处理量和 5 条规则（12 个月）
    * [Notification Hubs](https://azure.microsoft.com/services/notification-hubs/) - 1 百万条推送通知
    * [Bandwidth](https://azure.microsoft.com/pricing/details/bandwidth/) - 15GB 出站流量（12 个月）
    * [Cosmos DB](https://azure.microsoft.com/services/cosmos-db/) - 25GB 存储和 1000 RU 预配吞吐量
    * [Static Web Apps](https://azure.microsoft.com/pricing/details/app-service/static/) - 构建、部署和托管静态应用及 Serverless Functions，提供免费 SSL、身份验证/授权和自定义域名
    * [Storage](https://azure.microsoft.com/services/storage/) - 100GB LRS 事务（Azure Files）、5GB Blob 存储、10GB LRS 归档存储、2 个 64GB SSD（12 个月）
    * [Cognitive Services](https://azure.microsoft.com/services/cognitive-services/) - AI/ML API（计算机视觉、翻译、人脸检测、机器人等），免费套餐包含有限的事务额度
    * [Cognitive Search](https://azure.microsoft.com/services/search/#features) - 基于 AI 的搜索和索引服务，免费处理 10,000 个文档
    * [Azure Kubernetes Service](https://azure.microsoft.com/services/kubernetes-service/) - 托管 Kubernetes 服务，集群管理免费
    * [Event Grid](https://azure.microsoft.com/services/event-grid/) - 每月 100K 次操作
    * [Service Bus](https://azure.microsoft.com/products/service-bus/) - Standard 层基础单元提供 750 小时和 13 百万次操作（12 个月）
    * 完整详细清单 - https://azure.microsoft.com/free/

  * [Oracle Cloud](https://www.oracle.com/cloud/)
    * 计算
       - 2 台基于 AMD 的计算虚拟机，每台配有 1/8 OCPU 和 1 GB 内存
       - 2 个基于 Arm 的 Ampere A1 核心和 12 GB 内存，可用作 1 台虚拟机或最多 2 台虚拟机
       - 当实例被[判定为空闲](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm#compute__idleinstances)时，将被回收
    * Block Volume - 2 个卷，总计 200 GB（用于计算）
    * Object Storage - 10 GB
    * Load balancer - 1 个实例，带宽为 10 Mbps
    * Databases - 2 个 DB，每个 20 GB
    * Monitoring - 500 百万个摄取数据点、1 十亿个检索数据点
    * Bandwidth - 每月 10 TB 出口流量；基于 x64 的虚拟机速度限制为 50 Mbps，基于 ARM 的虚拟机为每个核心 500 Mbps
    * Public IP - 虚拟机可用 2 个 IPv4，负载均衡器可用 1 个 IPv4
    * Notifications - 每月 1 百万个投递选项、每月发送 1000 封邮件
    * 完整详细清单 - https://www.oracle.com/cloud/free/

  * [IBM Cloud](https://www.ibm.com/cloud/free/)
    * Cloudant 数据库 - 1 GB 数据存储
    * Db2 数据库 - 100MB 数据存储
    * API Connect - 每月 50,000 次 API 调用
    * Availability Monitoring - 每月 3 百万个数据点
    * Log Analysis - 每天 500MB 日志
    * 完整详细清单 - https://www.ibm.com/cloud/free/

  * [Cloudflare](https://www.cloudflare.com/)
    * [Application Services](https://www.cloudflare.com/plans/) - 无限量域名的免费 DNS、DDoS 防护、CDN 和免费 SSL、防火墙规则和页面规则、WAF、机器人缓解、免费不限量速率限制（每个域名 1 条规则）、分析、电子邮件转发
    * [Zero Trust & SASE](https://www.cloudflare.com/plans/zero-trust-services/) - 最多 50 位用户、24 小时活动日志记录、3 个网络位置
    * [Cloudflare Tunnel](https://www.cloudflare.com/products/tunnel/) - 你可以通过隧道将本地运行的 HTTP 端口暴露到 trycloudflare.com 上的随机子域名，使用 [Quick Tunnels](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/do-more-with-tunnels/trycloudflare/) 即可，无需账号。更多功能（TCP 隧道、负载均衡、VPN）可在 [Zero Trust](https://www.cloudflare.com/products/zero-trust/) 免费套餐中使用。
    * [Workers](https://developers.cloudflare.com/workers/) - 在 Cloudflare 全球网络上免费部署 Serverless 代码，每天 100k 次请求。
    * [Workers KV](https://developers.cloudflare.com/kv) - 每天 100k 次读取请求、1000 次写入请求、1000 次删除请求、1000 次列表请求，1 GB 存储数据
    * [R2](https://developers.cloudflare.com/r2/) - 每月 10 GB、1 百万次 Class A 操作、10 百万次 Class B 操作
    * [D1](https://developers.cloudflare.com/d1/) - 每天读取 5 百万行、每天写入 100k 行、1 GB 存储
    * [Pages](https://developers.cloudflare.com/pages/) - 在 Cloudflare 快速、安全的全球网络上开发和部署 Web 应用。每月 500 次构建、100 个自定义域名、集成 SSL、无限量可访问席位、无限量预览部署，并可通过 Cloudflare Workers 集成实现全栈能力。
    * [Queues](https://developers.cloudflare.com/queues/) - 每月 1 百万次操作
    * [TURN](https://developers.cloudflare.com/calls/turn/) - 每月 1TB 免费（出站）流量。

  * [Zoho](https://www.zoho.com) - Zoho 最初是一家电子邮件提供商，如今提供一系列服务，其中部分服务有免费套餐。提供免费套餐的服务列表：
    * [Catalyst by Zoho](https://catalyst.zoho.com) -  提供丰富[免费套餐](https://catalyst.zoho.com/free-tier.html)的 PaaS/全栈云平台
    * [Zoho Apptics](https://www.zoho.com/apptics/) - 统一且可操作的产品分析工具，可监控性能、分析用户行为并收集移动、Web 和桌面应用的反馈，并提供慷慨的永久免费套餐。
    * [电子邮件](https://zoho.com/mail) 免费供 5 位用户使用。每位用户 5GB，附件上限 25 MB，一个域名。
    * [Zoho Assist](https://www.zoho.com/assist) - Zoho Assist 永久免费套餐包含 1 个并发远程支持许可证，以及 5 个可无限期使用的无人值守计算机许可证，供专业和个人用途使用。
    * [Sprints](https://zoho.com/sprints) 免费供 5 位用户使用，包含 5 个项目和 500MB 存储。
    * [Docs](https://zoho.com/docs) - 免费供 5 位用户使用，上传上限为 1 GB，存储空间为 5GB。附带 Zoho Office Suite（Writer、Sheets 和 Show）。
    * [Projects](https://zoho.com/projects) - 免费供 3 位用户使用，包含 2 个项目，附件上限为 10 MB。同一套餐也适用于 [Bugtracker](https://zoho.com/bugtracker)。
    * [Connect](https://zoho.com/connect) - 免费团队协作服务，供 25 位用户使用，包含 3 个群组、3 个自定义应用、3 个 Boards、3 个 Manuals 和 10 个集成，以及频道、活动和论坛。
    * [Meeting](https://zoho.com/meeting) - 会议最多支持 3 位参会者，网络研讨会最多支持 10 位参会者。
    * [Vault](https://zoho.com/vault) - 个人可使用密码管理服务。
    * [Showtime](https://zoho.com/showtime) - 另一款用于培训的会议软件，远程会议最多支持 5 位参会者。
    * [Notebook](https://zoho.com/notebook) - Evernote 的免费替代品。
    * [Wiki](https://zoho.com/wiki) - 免费供 3 位用户使用，提供 50 MB 存储、无限量页面、zip 备份、RSS 和 Atom 源、访问控制和可自定义 CSS。
    * [Subscriptions](https://zoho.com/subscriptions) - 经常性计费管理服务，免费供 1 位用户管理 20 位客户/订阅，所有支付托管均由 Zoho 完成。会存储最近 40 条订阅指标
    * [Checkout](https://zoho.com/checkout) - 产品计费管理，包含 3 个页面，最多可处理 50 笔付款。
    * [Desk](https://zoho.com/desk) - 客户支持管理服务，包含 3 位客服、私有知识库和电子邮件工单。可与 [Assist](https://zoho.com/assist) 集成，支持 1 位远程技术人员和 5 台无人值守计算机。
    * [Cliq](https://zoho.com/cliq) - 团队聊天软件，提供 100 GB 存储、无限量用户、每个频道最多 100 位用户和 SSO。
    * [Campaigns](https://zoho.com/campaigns) - 电子邮件营销
    * [Forms](https://zoho.com/forms) - 表单创建工具
    * [Sign](https://zoho.com/sign) - 无纸化签名
    * [Surveys](https://zoho.com/surveys) - 在线调查
     * [Bookings](https://zoho.com/bookings) - 预约安排

**[⬆️ 返回顶部](#table-of-contents)**

<a id="cloud-management-solutions"></a>
## 云管理解决方案

  * [Brainboard](https://www.brainboard.co) - 以协作方式可视化构建和管理端到端云基础设施的解决方案。
  * [Cloud 66](https://www.cloud66.com/) - 个人项目免费（包括 1 台部署服务器、1 个静态网站）；Cloud 66 为你提供在任何云上构建、部署和扩展应用所需的一切，无需为“服务器相关事务”头疼。
  * [Cloud Cost Analyzer](https://cca.dragonfractal.com/) - 扫描 AWS 和 Azure，通过 92 项自动化检查查找成本浪费，包括空闲 NAT 网关、gp2 卷和过度预配的实例。通过只读、面向开发者的 CLI 获取节省金额估算。免费套餐支持扫描一个 AWS 账号中的最多 5,000 个资源。付费套餐提供资源 ID 和精确的修复步骤。
  * [deployment.io](https://deployment.io) - Deployment.io 帮助开发者在 AWS 上自动化部署。免费套餐中，开发者（单用户）可部署不限数量的静态网站、Web 服务和环境。每月免费提供 10 次作业执行，免费套餐包含预览和自动部署。
  * [Parsivex](https://www.parsivex.com) - Parsivex 扫描你的 AWS 账号，查找空闲 EC2、未挂载的 EBS、规格过大的 RDS、过时快照、NAT 网关过度使用等问题。免费套餐每月为一个 AWS 账号提供一次扫描，并返回每月浪费总额和分类明细。付费套餐可查看逐项结果并安排重新扫描。
  * [Pulumi](https://www.pulumi.com/) - 现代化的基础设施即代码平台，允许你使用熟悉的编程语言和工具来构建、部署和管理云基础设施。
  * [scalr.com](https://scalr.com/) - Scalr 是 Terraform Automation and COllaboration (TACO) 产品，用于改进由 Terraform 管理的基础设施和配置的协作与自动化。全面支持 Terraform CLI、OPA 集成和分层配置模型。不收取 SSO 费用。包含所有功能。每月最多可免费运行 50 次。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="source-code-repos"></a>
## 源代码仓库

  * [Bitbucket](https://bitbucket.org/) - 最多供 5 位用户使用的无限量公开和私有 Git 仓库，包含用于 CI/CD 的 Pipelines
  * [Codeberg](https://codeberg.org/) - 为免费和开源项目提供无限量公开和私有 Git 仓库（协作者数量不限）。由 [Forgejo](https://forgejo.org/) 提供支持。通过 [Codeberg Pages](https://codeberg.page/) 托管静态网站。通过 [Codeberg's CI](https://docs.codeberg.org/ci/) 托管 CI/CD。通过 [Codeberg Translate](https://translate.codeberg.org/) 托管翻译。包含软件包和容器托管、项目管理和问题跟踪
  * [framagit.org](https://framagit.org/) - Framagit 是 Framasoft 的软件托管平台，基于 Gitlab 软件，包含 CI、静态页面、项目页面和问题跟踪。
  * [GitGud](https://gitgud.io) - 无限量私有和公开仓库。永久免费。由 GitLab 和 Sapphire 提供支持。包含 CI/CD、静态托管、容器注册表、项目管理和问题跟踪。
  * [GitHub](https://github.com/) - 无限量公开仓库和无限量私有仓库（协作者数量不限）。包含 CI/CD、开发环境、静态托管、软件包和容器托管、项目管理及 AI Copilot
  * [gitlab.com](https://about.gitlab.com/) - 无限量公开和私有 Git 仓库，最多支持 5 位协作者。包含 CI/CD、静态托管、容器注册表、项目管理和问题跟踪
  * [heptapod.net](https://foss.heptapod.net/) - Heptapod 是 GitLab Community Edition 的友好分支，支持 Mercurial
  * [pijul.com](https://pijul.com/) - 免费且开源的分布式版本控制系统，仓库数量不限。其独特之处在于基于可靠的补丁理论，因此易于学习、使用和分发。解决 git/hg/svn/darcs 中的许多问题。
  * [projectlocker.com](https://projectlocker.com) - 1 个免费的私有项目（Git 和 Subversion），提供 50 MB 空间
  * [RocketGit](https://rocketgit.com) - 基于 Git 的仓库托管服务。公开和私有仓库数量不限。
  * [savannah.gnu.org](https://savannah.gnu.org/) - 为自由软件项目（GNU 项目）提供协作式软件开发管理系统
  * [savannah.nongnu.org](https://savannah.nongnu.org/) - 为非 GNU 项目提供协作式软件开发管理系统
  * [Upstream](https://upstream.codes/) - 每秒超过 10,000 次推送，速度最快的 Git 托管服务。提供 100 个免费仓库，可公开或私有，支持 LFS、合并检查、语义代码搜索和 AI

**[⬆️ 返回顶部](#table-of-contents)**

<a id="apis-data-and-ml"></a>
## API、数据和 ML

  * [Abstract API](https://www.abstractapi.com) - 面向多种用途的 API 套件，包括 IP 地理定位、电话号码验证或电子邮件验证。
  * [AlphaAI](https://alphai.io/developers) - 金融新闻 API 和 MCP 服务器。每篇文章都会获得逐股票代码的影响分析、类别和 1-10 相关性评分；SEC Form 4 内部人申报文件会转化为带评分的事件。REST 和 MCP 免费套餐均包含每分钟 20 次、每天 100 次请求，无需银行卡。
  * [AnyHook](https://anyhook.net) - 入站 webhook 中继：将 Stripe、GitHub 或 LINE bot webhook 指向此服务，它会在将每个事件发送给处理程序之前先存储事件；当你的端点宕机时自动重试，并保留可供重放的日志。无需账号即可通过 API 创建端点。免费套餐包含每月 3,000 个事件、1 个应用、3 次重试和 3 天保留期，无需信用卡。
  * [Apify](https://www.apify.com/) - Web 抓取和自动化平台，可为任何网站创建 API 并提取数据。提供现成的抓取器、集成代理和定制解决方案。免费套餐每月包含 $5 平台额度。
  * [APITemplate.io](https://apitemplate.io) - 通过简单的 API 或 Zapier 和 Airtable 等自动化工具自动生成图像和 PDF 文档。无需 CSS/HTML。免费套餐每月提供 50 张图片和 3 个模板。
  * [APIVerve](https://apiverve.com) - 免费使用 120 多个 API，注重品质、一致性和可靠性。免费套餐每月最多包含 50 个 API Token。（可能已于 2025-06-25 下线）
  * [App AI Gateway](https://appaigateway.com/) - 用于从 iOS 应用调用 AI 提供商的网关/代理，无需随应用发布提供商密钥，也无需自建后端。仅允许来自真实应用的请求，并通过 App Attest 进行验证，还可按用户和应用设置速率限制和预算。免费套餐每月包含 1,000 次请求，无需银行卡。
  * [Beeceptor](https://beeceptor.com) - 无代码、基于云的平台，用于模拟和调试多协议 API（REST、SOAP、gRPC 和 GraphQL），提供即时服务器、基于规则的逻辑、CRUD 和有状态模拟、代理以及 CORS 管理，助力更快集成和测试。免费套餐每天包含 50 次请求，并提供公开仪表板/端点，任何拥有仪表板 URL 的人都能查看已提交的请求和响应。
  * [Beliq](https://beliq.eu) - 欧洲电子发票 REST API 平台，支持生成、验证和交付电子发票。免费套餐每月包含 20 份正式文档，以及 400 份沙盒文档（无需银行卡）。
  * [BigDataCloud](https://www.bigdatacloud.com/) - 为现代 Web 提供快速、准确且免费的 API（不限量或每月最多 10K-50K 次），涵盖 IP 地理定位、反向地理编码、网络洞察、电子邮件和电话验证、客户端信息等。
  * [Brave Search API](https://brave.com/search/api/) - 独立的 Web、新闻、图像、视频搜索和 AI/LLM 上下文 API，适用于 RAG 流水线和 AI Agent。免费套餐包含每月 $5 额度（验证时需要信用卡）。
  * [Browse AI](https://www.browse.ai) - 提取和监控 Web 数据。每月免费提供 1k 个额度，相当于 1k 次并发请求。
  * [Calendarific](https://calendarific.com) - 面向 200 多个国家的企业级公共假日 API 服务。免费套餐每月包含 500 次调用。
  * [Canopy](https://www.canopyapi.co/) - 用于 Amazon.com 商品、搜索和类别数据的 GraphQL API。免费套餐每月包含 100 次调用。
  * [CarAPI.dev](https://carapi.dev) - 全面的汽车数据 API，提供 VIN 解码、被盗车辆检查、车辆估值、检测数据等。免费套餐的全部 9 个端点合计每月包含 100 次请求。
  * [CatchDoms](https://catchdoms.com) - 汇总来自 16 个市场的过期和即将删除的域名列表，并提供 SEO 增强信息（反向链接、Trust Flow、Wayback 历史记录）和质量评分。免费套餐：10 个已解锁列表、5 个收藏、3 个已保存搜索。注册后可享受 7 天 Pro 试用，包含完整 REST API 和 MCP 服务器访问权限。
  * [Cloudmersive](https://cloudmersive.com/) - 实用工具 API 平台，可全面使用丰富的 API 库，包括文档转换、病毒扫描等；每月 600 次调用，仅限北美 AZ，最大文件大小 2.5MB。
  * [CometML](https://www.comet.com/site/) - MLOps 平台，提供实验跟踪、模型生产管理、模型注册和完整数据沿袭，覆盖从训练到生产的工作流程。个人和学术用户可免费使用。
  * [Commerce Layer](https://commercelayer.io) - 可组合式商务 API，可从任何前端构建、下单和管理订单。开发者套餐每月允许免费处理 100 个订单，最多支持 1,000 个 SKU。
  * [Composio](https://composio.dev/) - 面向 AI Agent 和 LLM 的集成平台。可集成代理互联网中的 200 多种工具。
  * [Context.dev](https://www.context.dev/) - Web 抓取 API，每月提供 1,000 个 API 额度（1,000 次标准抓取），另有一次性提供的 10,000 次 Logo Link 请求，无需信用卡。
  * [Conversion Tools](https://conversiontools.io/) - 在线文件转换器，支持文档、图像、视频、音频和电子书。提供 REST API，以及 Node.js、PHP、Python 库。付费套餐支持最大 50 GB 的文件。免费套餐受文件大小（20MB）和转换次数（每天 30 次、每月 300 次）限制。
  * [cors.dev](https://cors.dev/) - 用于从前端代码调用第三方 API 的 CORS 代理：在任何 HTTPS URL 前添加 `https://proxy.cors.dev/`。GET 和 HEAD 请求免费，无需注册或 API 密钥；每个 IP 每分钟 600 次请求，响应最大 1 MiB，无月度额度限制。
  * [Country-State-City Microservice API](https://country-state-city.rebuscando.info/) - API 和微服务，提供国家、地区、省份、城市、邮政编码等丰富信息。免费套餐每天最多支持 100 次请求。
  * [Coupler](https://www.coupler.io/) - 可在应用之间同步数据的数据集成工具。可创建实时仪表板和报告、转换和处理数值，并收集和备份洞察数据。免费套餐仅限 1 位用户、1 个数据连接、1 个数据源和 1 个数据目标。此外还需要手动刷新数据。
  * [CraftMyPDF](https://craftmypdf.com) - 使用可重复利用的模板，通过拖放式编辑器和简单 API 自动生成 PDF 文档。免费套餐每月提供 100 份 PDF 和 3 个模板。
  * [Cube](https://cube.dev/) - Cube 帮助数据工程师和应用开发者访问现代数据存储中的数据，将其整理为一致的定义，并交付给每个应用。使用 Cube 最快捷的方式是通过 Cube Cloud，其免费套餐每天最多支持 1,000 次查询。
  * [CurlHub](https://curlhub.io) - 用于检查和调试 API 调用的代理服务。免费套餐每月包含 10,000 次请求。
  * [CurrencyBeacon](https://currencybeacon.com/) - 面向金融科技应用的实时货币数据 API。免费套餐每月包含 5,000 次调用。
  * [CustomJS](https://www.customjs.space) - HTML 转 PDF、PDF 转 PNG/文本以及 PDF 合并/提取/合并 API。免费套餐每月提供 600 次调用。
  * [Data Fetcher](https://datafetcher.com) - 无需代码即可将 Airtable 连接到任何应用或 API。提供类似 Postman 的界面，可在 Airtable 中运行 API 请求。内置与数十种应用的集成。免费套餐每月包含 100 次运行。
  * [Dataimporter.io](https://www.dataimporter.io) - 用于连接、清理和导入数据到 Salesforce 的工具。免费套餐每月最多包含 20,000 条记录。
  * [Datalore](https://datalore.jetbrains.com) - Jetbrains 提供的 Python 笔记本。每月包含 10 GB 存储和 120 小时运行时间。
  * [DB Designer](https://www.dbdesigner.net/) - 基于云的数据库架构设计和建模工具，免费入门套餐可创建 2 个数据库模型，每个模型包含 10 张表。
  * [DB-IP](https://db-ip.com/api/free) - 免费 IP 地理定位 API，每个 IP 每天可请求 1k 次。采用 CC-BY 4.0 许可的 lite 数据库也免费。
  * [DeepAR](https://developer.deepar.ai) - 通过一个 SDK 在任何平台上使用增强现实面部滤镜。免费套餐最多支持每月 10 位活跃用户（MAU），并可跟踪最多 4 张人脸
  * [Deepnote](https://deepnote.com) - 新型数据科学笔记本。兼容 Jupyter，支持实时协作和云端运行。免费套餐包含无限量个人项目、无限量基础计算机（5GB RAM 和 2vCPU），以及最多 3 位编辑者的团队。
  * [Disease.sh](https://disease.sh/) - 免费 API，提供准确数据，用于构建与 Covid-19 相关的实用应用。
  * [DocSpring](https://docspring.com) - 填写 PDF 表单、生成 PDF 和 Word 文档，并收集电子签名。免费开发者套餐包含无限量测试 PDF 和每月 10 份已填写 PDF。最多支持 10 个模板、2 位用户和 2 个集成。无需信用卡，没有时间限制。
  * [Doczilla](https://www.doczilla.app/) - SaaS API，可直接从 HTML/CSS/JS 代码生成截图或 PDF。免费套餐每月允许生成 250 份文档。
  * [Doppio](https://doppio.sh/) - 托管 API，采用顶尖渲染技术生成并私密存储 PDF 和截图。免费套餐每月允许生成 400 份 PDF 和截图。
  * [Doqlo](https://doqlo.com/) - 使用 Web 应用或公共 API，根据 CSV 批量填写 PDF 表单并进行邮件合并。免费套餐每月包含 100 份输出 PDF。
  * [Dynamic Document API](https://dynamicdocumentapi.com/) - 将数据转换为像素级精准的 PDF 和图像。免费套餐每月包含 50 次渲染，并可使用模板库中的 2 个模板或你自己的模板。
  * [DynamicDocs](https://advicement.io) - 基于 LaTeX 模板，通过 JSON 转 PDF API 生成 PDF 文档。免费套餐每月允许调用 API 50 次，并可访问模板库。
  * [Earnings Feed](https://earningsfeed.com/api) - SEC 文件、内部人交易和机构持仓实时 API。免费套餐每分钟包含 15 次请求。
  * [Estuary](https://estuary.dev/) - 实时数据集成平台，支持 CDC、流处理和批量数据集成，提供 200 多个托管连接器。免费套餐每月包含 10 GB 数据传输，最多可运行 2 个连接器实例，没有时间限制，也无需信用卡。
  * [Export SDK](https://exportsdk.com) - PDF 生成器 API，配备拖放式模板编辑器，并提供 SDK 和无代码集成。免费套餐每月包含 250 页、无限量用户和 3 个模板。
  * [Financial Data](https://financialdata.net/) - 股票市场和金融数据 API。免费套餐每天允许 300 次请求。
  * [finlight](https://finlight.me) - 实时金融新闻 API，提供实体解析（股票代码、ISIN）和情绪标注，可通过 REST、WebSocket、webhooks 和 MCP 服务器访问。免费套餐：REST 和 MCP 每月均可请求 5,000 次，文章延迟 12 小时，无需银行卡。
  * [Firecrawl](https://www.firecrawl.dev/) - 可抓取网站并将其转换为整洁、适合 LLM 使用的 Markdown 或结构化数据的 API，能够处理 JavaScript 渲染、代理和速率限制。免费套餐每月包含 1,000 个额度，无需信用卡。
  * [flaky](https://flakyapi.dev) - 模拟 API，可粘贴 JSON 并模拟延迟、错误、请求失败和格式错误响应等 API 问题。无需密钥每天可请求 1,000 次，使用免费密钥每天可请求 10,000 次。没有付费套餐。
  * [Formfeed](https://formfeed.dev) - 通过简单的 API 或 Zapier 和 Make 等自动化工具，根据 JSON 生成 PDF 和图像。免费套餐每月包含 100 次免费 PDF 转换。
  * [FraudLabs Pro](https://www.fraudlabspro.com) - 检查订单交易是否存在信用卡支付欺诈。该 REST API 会根据订单输入参数检测所有可能的欺诈特征。Free Micro 套餐每月包含 500 笔交易。
  * [FreeIPAPI](https://freeipapi.com) - 面向商业和非商业用户的免费、快速、可靠的 IP 地理定位 API，提供 JSON 格式数据
  * [Geolocated.io](https://geolocated.io) - IP 地理定位 API，服务器分布于多个大洲，免费套餐每天提供 2,000 次请求。
  * [Hex](https://hex.tech/) - 面向笔记本、数据应用和知识库的协作数据平台。免费社区套餐最多支持 5 个项目。
  * [Hook0](https://www.hook0.com/) - Hook0 是一款开源的 Webhooks 即服务（WaaS），让在线产品轻松提供 webhooks。免费每天最多分发 100 个事件，并保留 7 天历史记录。
  * [Hoppscotch](https://hoppscotch.io) - 免费、快速且美观的 API 请求构建工具。
  * [HS Ping](https://hsping.com) - 多国家 HS（协调制度）和 HTS（协调关税制度）代码查询 API，免费套餐每天提供 100 次查询。
  * [huggingface.co](https://huggingface.co) - 为 Pytorch、TensorFlow 和 JAX 构建、训练和部署 NLP 模型。每月免费处理最多 30k 个输入字符。
  * [Insomnia](https://insomnia.rest) - 开源 API 客户端，可用于设计和测试 API，支持 REST 和 GraphQL
  * [Inngest](https://www.inngest.com) - 面向 TypeScript、Python 和 Go 的持久化执行与事件驱动工作流。Hobby 套餐免费，每月包含 50k 次执行、5 个并发步骤、摄取 500k 个事件，无需信用卡。
  * [Invantive Cloud](https://cloud.invantive.com/) - 使用 Invantive SQL 或 OData4（通常用于 Power BI 或 Power Query）访问 70 多个（云）平台，例如 Exact Online、Twinfield、ActiveCampaign 或 Visma。包含数据复制和交换功能。开发者和实施顾问可使用免费套餐。特定平台可免费使用，但数据量有限制。
  * [IP Geolocation API by ipwho.org](https://ipwho.org/) - 每天免费请求 2,000 次。快速、企业级的 API，价格亲民。受到开发者、企业、政府和教育客户信赖。服务器分布于 12 个以上区域。
  * [IP Geolocation API](https://www.abstractapi.com/ip-geolocation-api) - 来自 Abstract 的 IP 地理定位 API，提供 1,000 次免费请求。
  * [IP Geolocation](https://ipgeolocation.io/) - IP 地理定位 API，为开发者提供永久免费套餐，每天最多 1,000 次请求。
  * [ip-api](https://ip-api.com) - IP 地理定位 API，非商业用途免费，无需 API 密钥；免费套餐限制为同一 IP 地址每分钟 45 次请求。
  * [IP.City](https://ip.city) - 每天免费进行 100 次 IP 地理定位请求
  * [IP2Location.io](https://www.ip2location.io/) - 免费增值、快速且可靠的 IP 地理定位 API。获取城市、坐标、ISP、ASN、AS 数据等。免费套餐每月包含 50k 个额度。IP2Location.io 还每月提供 500 次免费 WHOIS 和托管域名查询。查看域名注册详情，并查找托管在特定 IP 上的域名。升级到付费套餐可使用更多功能。
  * [Proxmint GeoIP](https://proxmint.com/tools/ip-lookup) — 免费 IP → 国家/城市/ASN JSON API，无需密钥，开放 CORS。MaxMind GeoLite2。
  * [ip2geo.dev](https://ip2geo.dev) - IP 地理定位 API，可将 IP 地址转换为位置数据，包括城市、国家、时区、ASN 和货币。免费套餐每月包含 1,000 次请求。
  * [IP99](https://ip99.com/) - IP 风险和地理定位 API，提供被动 DNS 和证书透明度。无需密钥即可免费使用：每天 500 次 IP 查询；每天 10 次域名/证书试用查询。
  * [ipaddress.sh](https://ipaddress.sh) - 简单的服务，可通过不同[格式](https://about.ipaddress.sh/)获取公网 IP 地址。
  * [ipapi.is](https://ipapi.is/) - 面向开发者的可靠 IP 地址 API，具有出色的托管检测能力。免费套餐无需注册即可查询 1000 次。
  * [ipapi](https://ipapi.co/) - Kloudend, Inc 提供的 IP 地址定位 API。这是一款基于 AWS 构建、受到《财富》500 强企业信赖的可靠地理定位 API。免费套餐无需注册，每月提供 30k 次查询（每天 1k 次）。
  * [ipbase.com](https://ipbase.com) - IP 地理定位 API，永久免费套餐每月提供 150 次请求。
  * [IPDatum](https://www.ipdatum.com) - IPv4/IPv6 地理定位、ASN 和 12 信号 VPN/代理/Tor/云/任播分类 API，提供置信半径。免费套餐无需注册每天包含 1,000 次请求；使用免费 API 密钥则每天包含 50,000 次请求（每批最多 100 个 IP）。
  * [IPinfo](https://ipinfo.io/) - 快速、准确且免费的 IP 地址数据 API（每月最多 50k 次）。提供地理定位、公司、运营商、IP 范围、域名、滥用联系信息等详细数据的 API。所有付费 API 均可免费试用。
  * [IPLocate](https://www.iplocate.io) - IP 地理定位 API，每天最多免费请求 1,000 次。包含代理/VPN/托管检测、ASN 数据、IP 到公司的映射等。IPLocate 还提供可免费下载的 IP 到国家和 IP 到 ASN 数据库，格式为 CSV 或兼容 GeoIP 的 MMDB。
  * [IPTrace](https://iptrace.io) - 极其简单的 API，为企业提供可靠且实用的 IP 地理定位数据，每月提供 50,000 次免费查询。
  * [JSON IP](https://getjsonip.com) - 返回发起请求的客户端公网 IP 地址。免费套餐无需注册。利用 CORS，可以通过客户端 JS 直接从浏览器请求数据。适用于监控客户端和服务器 IP 变化的服务。请求次数不限。
  * [JSON to Table](https://jsontotable.org) - 将 JSON 转换为交互式表格，便于在线快速查看、编辑和共享。
  * [JSON2Video](https://json2video.com) - 视频编辑 API，可自动生成视频营销和社交媒体视频，支持编程或无代码方式。
  * [JSONing](https://jsoning.com/api/) - 根据一个 JSON 对象创建模拟 REST API，并自定义 HTTP 状态码、请求头和响应体。
  * [Jsonpage](https://jsonpage.com/en/) - 面向法国及其他 13 个国家的企业数据 API（SIREN、SIRET、增值税核查）。免费套餐：每天 1,000 次请求，无需信用卡。
  * [Kardinal](https://kardinal.ai/) - 面向配送和现场服务车队的路线优化 API：支持多车辆路径规划、带时间窗、车辆容量及其他现实约束，AI Agent 也可使用。免费套餐包含永不过期的 1,000 个停靠点，无需信用卡。
  * [Labelixa](https://labelixa.com) - Zebra ZPL 标签渲染和验证 API 及浏览器查看器。免费套餐包含匿名渲染额度和无水印条码生成，无需卡片。
  * [LayerCall](https://www.layercall.com) - 一次调用即可为 IP、电子邮件、电话、域名或设备进行欺诈和信任评分，并提供授权和 Web Bot Auth 验证，供 AI Agent 使用。免费每月查询 1,000 次，无需银行卡。
  * [LoginLlama](https://loginllama.app) - 登录安全 API，可检测欺诈性和可疑登录，并通知你的客户。免费每月处理 1,000 次登录。
  * [Market Data API](https://www.marketdata.app) - 提供股票、期权、共同基金等的实时和历史金融数据。永久免费 API 层级每天允许免费进行 100 次 API 请求。
  * [Maxim AI](https://getmaxim.ai/) - 模拟、评估和观测你的 AI Agent。Maxim 是一个端到端评估和可观测性平台，帮助团队可靠地交付 AI Agent，速度提升 5 倍以上。独立开发者和小型团队（3 席位）可永久免费使用。
  * [microlink.io](https://microlink.io/) - 将任何网站转换为数据，例如元标签规范化、美观的链接预览、抓取能力或作为服务的截图。每天免费请求 50 次。
  * [Mintlify](https://mintlify.com) - 现代 API 文档标准。提供美观、易于维护的 UI 组件、应用内搜索和交互式 playground。1 位编辑者可免费使用。
  * [MockAPI](https://www.mockapi.io/) - MockAPI 是一款简单工具，可快速模拟 API、生成自定义数据，并通过 RESTful 界面执行操作。MockAPI 旨在作为原型设计、测试和学习工具。免费提供 1 个项目，每个项目 2 个资源。
  * [Mockerito](https://mockerito.com/) - 免费的模拟 REST API 服务，涵盖 9 个领域的真实数据（电子商务、金融、医疗、教育、招聘、社交媒体、股票市场、天气和航空）。无需强制注册，无需 API 密钥，请求次数不限。非常适合前端原型设计、API 测试以及 Web 开发的学习和教学。
  * [Mockfly](https://www.mockfly.dev/) - Mockfly 是值得信赖的开发工具，用于 API 模拟和功能标志管理。通过直观的界面快速生成和控制模拟 API。免费套餐每天提供 500 次请求。
  * [Mocko.dev](https://mocko.dev/) - 代理你的 API，选择在云端模拟哪些端点并检查流量，全部免费。加速你的开发和集成测试。
  * [Multi-Exit IP Address Checker](https://ip.alstra.ca/) -  免费、简单的工具，可检查你在多个节点上的出口 IP 地址，并了解你的 IP 在不同全球区域和服务中呈现的样子。可用于测试基于规则的 DNS 分流工具，例如 Control D。
  * [NASdisks Drive Data API](https://www.nasdisks.com/data/) - 免费、无需密钥、支持 CORS 的 API，提供 NAS HDD/SSD 规格、按型号的 CMR/SMR 分类，以及源自 Backblaze Drive Stats 的年化故障率。返回 JSON 或 CSV，采用 CC BY 4.0 许可，无需注册。
  * [Network Data Labs](https://www.networkdatalabs.com) - IP 地理定位 API，提供准确半径和置信级别、ASN，以及 Tor、已知 VPN、隐私中继和托管信号。免费套餐每天包含 1,000 次请求。
  * [News API](https://newsapi.org) - 使用代码搜索网络新闻，并获取 JSON 结果。开发者每天可免费进行 100 次查询。文章延迟 24 小时提供。
  * [nosocial Embed API](https://nosocial.eu/api-docs) - 面向开发者的免费 API，可在其网站上嵌入来自 X、Instagram、TikTok、YouTube、Bluesky、Threads、Facebook、Telegram、Reddit 和 LinkedIn 的公开帖子。它返回嵌入 HTML 以及任何所需的脚本，并以 JSON 格式提供。无需 API 密钥，也没有请求限制。
  * [OCR.Space](https://ocr.space/) - OCR API，可解析图像和 PDF 文件，并以 JSON 格式返回文本结果。每月免费处理 25,000 次请求，文件大小上限为 1MB。
  * [OpenAPI3 Designer](https://openapidesigner.com/) - 免费可视化创建 Open API 3 定义。
  * [Orshot](https://orshot.com) - 通过 API、n8n、Zapier 和 AI Agent，基于模板自动生成视频、PDF 和图像。可在可视化编辑器中设计模板（或从 Canva 或 Figma 导入），然后基于数据源自动批量生成。免费套餐每月包含 100 个渲染额度。
  * [Parseur](https://parseur.com) - 每月 20 页免费：从 PDF、电子邮件中提取数据。由 AI 驱动。完整的 API 访问权限。
  * [PDF-API.io](https://pdf-api.io) - PDF 自动化 API，提供可视化模板编辑器或 HTML 转 PDF、动态数据集成，以及通过 API 渲染 PDF。免费套餐包含 1 个模板，每月 100 份 PDF。
  * [PDFBolt](https://pdfbolt.com) - 面向开发者的 PDF 生成 API，注重隐私。提供受 Stripe 启发的文档，并每月包含 500 次免费 PDF 转换。
  * [Pexafy](https://docs.pexafy.com) - 跨 9 个免费照片源（Unsplash、Pexels、Pixabay、Kaboompics 等）的语义图像搜索 API，在单一 JSON 架构下提供 9M 多张照片，无需为每个源单独集成。支持自然语言查询、反向图像搜索，以及按颜色、方向和许可证筛选。读取端点开放 CORS，因此可在浏览器中运行。免费套餐每月包含 5,000 次 API 请求和 1 个密钥，无需应用审核。
  * [Pixela](https://pixe.la/) - 免费的日式流（daystream）数据库服务。所有操作均通过 API 执行。还可以使用热力图和折线图进行可视化。
  * [PlanVortex](https://planvortex.com) - 发布 API：可在你所有的社交网络（Instagram、Facebook、TikTok、YouTube、LinkedIn 等）中发布、排期，或读取评论和私信。包含 API、webhooks 和供 AI Agent 使用的 MCP，并提供 ChatGPT 插件。2 个关联账号永久免费，帖子、用户和 API 访问次数不限，无需信用卡。 
  * [PolyDoc](https://polydoc.tech) - 用于 HTML 转 PDF 和截图生成的 REST API。包含模板、PDF/A 和 PDF/UA 输出、注重隐私设计及更多功能。免费套餐每月包含 150 次转换。
  * [Posthook](https://posthook.io) - 调度 webhooks 在未来时间触发，支持自动重试、投递跟踪和失败告警。免费套餐每月包含 1,000 个 webhooks。
  * [Postman](https://postman.com) - 借助 API 开发协作平台 Postman，简化工作流程，更快地创建更好的 API。可永久免费使用 Postman App。Postman 云功能也在一定限制下永久免费。
  * [PrefectCloud](https://www.prefect.io/cloud/) - 完整的数据流自动化平台。免费套餐每月包含 5 个已部署工作流和 500 分钟的 Serverless 计算额度。
  * [Preset Cloud](https://preset.io/) - 托管的 Apache Superset 服务。最多 5 位用户的团队可永久免费使用，包含无限量仪表板和图表、无代码图表构建器和协作式 SQL 编辑器。
  * [Publora](https://publora.com) - 发布 API：通过一次 HTTPS 调用即可发布或排期到 10 个社交网络，或通过 AI Agent 使用 MCP 进行发布。永久免费：每月 15 篇帖子，3 个关联账号，除 X 之外的所有网络均可使用。
  * [Reducto](https://reducto.ai) - 将任何非结构化文档（PDF、XLSX、JPG、PPTX 等）转换为结构化 JSON 数据。可解析、提取数据并编辑 PDF 表单。免费套餐提供 15k 个免费额度，按需付费。
  * [Rendi](https://rendi.dev) - FFmpeg API，这是一款用于 FFmpeg 的 REST API，无需处理基础设施即可在线运行 FFmpeg。免费套餐包含每月处理额度和 4 个 vCPU。
  * [Rizamo](https://rizamo.com) - 社交媒体发布 API：通过 REST、webhooks 或面向 AI Agent 的 MCP 服务器，排期并发布到 Instagram、Facebook、TikTok、Threads、YouTube 等，并提供评论收件箱和分析功能。2 个关联账号永久免费，帖子不限量，包含所有功能，无需信用卡。
  * [ROIC.ai](https://www.roic.ai/) - 金融数据 API：提供 68k 多家公司的利润表、资产负债表、现金流和业绩电话会议记录（含音频和幻灯片）。免费套餐：每分钟 5 次请求，可查看 2 年历史数据，无需信用卡。
  * [Simplescraper](https://simplescraper.io) - 在每次操作后触发你的 webhook。免费套餐包含 100 个云端抓取额度。
  * [Geekflare API](https://geekflare.com/api/) - Geekflare API 可将网站抓取为 Markdown、截图、执行 TLS 扫描和 DNS 查询、测试加载时间等。免费套餐每月提供 500 个 API 额度（例如 500 次 DNS 查询、250 次 Web 抓取或 100 张截图）。请查看[额度映射](https://docs.geekflare.com/api/api-credit-mapping)。
  * [SmartParse](https://smartparse.io) - SmartParse 是数据迁移和 CSV 转 API 平台，提供节省时间和成本的开发者工具。免费套餐每月包含 300 个处理单元，并提供浏览器上传、数据隔离、熔断机制和任务告警等功能。
  * [Sofodata](https://www.sofodata.com/) - 从 CSV 文件创建安全的 RESTful API。上传 CSV 文件后即可通过其 API 立即访问数据，加快应用开发速度。免费套餐包含 2 个 API 和每月 2,500 次 API 调用。无需信用卡。
  * [Svix](https://www.svix.com/) - Webhooks 即服务。每月可免费发送最多 50,000 条消息。
  * [Tavily AI](https://tavily.com/) - 用于在线搜索、快速洞察和全面研究的 API，具备整理研究结果的能力。免费套餐每月包含 1000 次请求，无需信用卡。
  * [TemplateFox](https://templatefox.com) - PDF 生成 API，提供可视化模板编辑器、动态数据合并，以及 7 种语言的 SDK。免费套餐每月包含 60 份 PDF 和 3 个模板。
  * [The IP API](https://theipapi.com/) - IP 地理定位 API，每天免费请求 1000 次。提供 IP 地址的位置信息，包括国家、城市、地区等。
  * [TimeLogic API](https://timelogicapi.com) - 世界时间和时区 API，使用经过加密签名的 JSON 响应，因此可以验证时间未被篡改。可按时区、IP 地址或坐标获取当前时间，在各时区之间转换，检查夏令时变化，并进行工作日日期计算。为曾使用 worldtimeapi.org 的应用提供 WorldTimeAPI 兼容端点。免费套餐所有端点每月合计包含 10,000 次请求。
  * [timezone.io](https://www.timezone.io/docs/worldtimeapi) - 提供任何时区或 IP 地址的当前时间、UTC 偏移量和夏令时信息，与已停用的 WorldTimeAPI 兼容（客户端只需更改主机）。免费使用，无需 API 密钥或注册；每个 IP 每分钟 60 次请求，支持 HTTPS 或明文 HTTP。
  * [TinyMCE](https://www.tiny.cloud) - 富文本编辑 API。核心功能可免费无限量使用。
  * [Tomorrow.io Weather API](https://www.tomorrow.io/weather-api/) - 提供天气 API 免费套餐。提供具有全球覆盖、历史数据和天气监测方案的准确、最新天气预报。
  * [TradingCalendars](https://tradingcalendars.com) - 为 Market Holidays API 提供免费套餐（每天 10 次 API 调用，无需卡片）。面向金融科技和市场基础设施的 FX、银行、支付系统和交易所日历，并通过一个 API 为每个交易所提供实时开市、半日或休市状态。
  * [Treblle](https://www.treblle.com) - Treblle 帮助团队构建、交付和治理 API，具备高级 API 日志聚合、可观测性、文档和调试能力。所有功能均可免费使用，但免费套餐每月最多 250k 次请求。
  * [Trophy](https://trophy.so) - Trophy 是面向消费级应用的游戏化层。使用预构建的 API 和开源 UI 组件即可上线成就、连胜、积分、排行榜等。最多 1,000 位月活跃用户可免费使用。
  * [UniRateAPI](https://unirateapi.com) - 提供实时汇率数据，覆盖 590 多种货币和加密货币。免费套餐可不限次调用 API，非常适合开发者以及金融类应用。
  * [URLpipe](https://urlpipe.dev) - 在网页 JavaScript 执行完成后读取其内容：提供 Markdown、截图、元数据、控制台错误和 Lighthouse 审计结果。每月免费提供 1000 个额度。
  * [vatcheckapi.com](https://vatcheckapi.com) - 简单且免费的增值税号验证 API。每月免费提供 150 次验证。
  * [vatnode](https://vatnode.dev) - 欧盟增值税号验证 REST API，结合 VIES 和各国税务登记数据库作为后备，并返回官方 VIES 咨询编号用于审计记录。免费套餐每月提供 100 次验证，无需信用卡。
  * [VPNDetection](https://vpndetection.io) - 针对任意 IP 地址的 VPN、代理和托管检测 API。免费套餐可查询 VPN、Tor 和中继标志、国家以及 ASN，无需 API 密钥、无需注册、没有月度上限。
  * [WeatherXu](https://weatherxu.com/) - 通过 API 提供全球天气数据，包括实时天气状况、逐小时和逐日预报以及天气预警。整合 AI 模型和机器学习系统，分析并融合多个天气模型，提供更精准的预报。免费套餐每月包含 10,000 次 API 调用。
  * [Webhooker](https://webhooker.eu/) - 托管在德国的 Webhook 网关。提供签名验证、重试、死信队列和重放功能。免费套餐：每月 10,000 个事件。
  * [WebScraping.AI](https://webscraping.ai) - 简单的 Web 抓取 API，内置解析、Chrome 渲染和代理功能。每月免费提供 2000 次 API 调用。
  * [What Is My IP](https://whatismyip.help) - 免费服务，可通过 API 检查你的公网 IPv4 和 IPv6 地址及相关请求数据，并提供多种输出格式，用于自动化、脚本和网络故障排查。
  * [What The Diff](https://whatthediff.ai) - 由 AI 驱动的代码审查助手。免费套餐限制为每月 25,000 个令牌（约合 10 个 PR）。
  * [Worklittle](https://docs.worklittle.com) - 提供 Jobs API 和 MCP 服务器，涵盖超过 7.5M 条开放职位列表：支持搜索、职位详情、公司搜索、薪资均值和市场统计。免费使用，无需银行卡。个人密钥每月免费提供 1,000 条搜索结果、10,000 次职位详情调用和 100 次统计调用。
  * [XFlux](https://www.xfluxapi.com) - X/Twitter 读取 REST API（支持资料、搜索、时间线）及账号监控功能。免费套餐：每月 1,000 次 API 调用、1 个监控器，可即时获取 API 密钥。付费套餐起价 $19/月，提供 HTTP webhooks 功能。
  * [wolfram.com](https://wolfram.com/language/) - 在云端提供基于内置知识的算法。
  * [wrapapi.com](https://wrapapi.com/) - 将任何网站转换为参数化 API。每月可调用 30k 次 API。
  * [Zipcodebase](https://zipcodebase.com) - 免费邮编 API，可访问全球邮政编码数据。每月免费提供 5,000 次请求。
  * [Zuplo](https://zuplo.com/) - 免费的 API 管理平台，可在边缘设计、构建和部署 API。几分钟内即可为任何 API 添加 API 密钥认证、速率限制、开发者文档和变现能力。原生支持 OpenAPI，可使用 Web 标准 API 和 TypeScript 完全编程。免费套餐最多提供 10 个项目、无限量生产边缘环境、每月 1 百万次请求和 10GB 出口流量。
  * [Metashot](https://metashot.io) — Open Graph (OG) 社交预览图像生成 API。通过 URL 参数为 Twitter、LinkedIn 和 Facebook 生成动态 1200×630 图片，并在 Cloudflare Workers 上进行边缘缓存。免费套餐：每月 1,000 次渲染。付费套餐起价 $12/月。
  * [Tinyfish](https://www.tinyfish.ai) - 免费的 Web 搜索和抓取 API，设有速率限制。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="artifact-repos"></a>
## 制品仓库

  * [Gemfury](https://gemfury.com) - 支持私有和公开的制品仓库，包括 Maven、PyPi、NPM、Go Module、Nuget、APT 和 RPM 仓库。公开项目可免费使用。
  * [jitpack.io](https://jitpack.io/) - 面向 GitHub 上 JVM 和 Android 项目的 Maven 仓库，公开项目可免费使用。
  * [paperspace](https://www.paperspace.com/) - 构建和扩展 AI 模型，开发、训练和部署 AI 应用。免费套餐提供：公开项目、5Gb 存储、基础实例。
  * [RepoFlow](https://repoflow.io) - RepoFlow 简化软件包管理，支持 npm、PyPI、Docker、Go、Helm 等格式。云端免费试用提供 10GB 存储、10GB 带宽、100 个软件包和无限量用户，也可自行托管，但仅供个人使用。
  * [RepoForge](https://repoforge.io) - 面向 Python、Debian、NPM 软件包和 Docker 注册表的私有云托管仓库。开源/公开项目可使用免费套餐。
  * [repsy.io](https://repsy.io) - 1 GB 免费私有/公开 Maven 仓库。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="tools-for-teams-and-collaboration"></a>
## 团队和协作工具

  * [3Cols](https://3cols.com/) - 免费的基于云的代码片段管理器，可支持个人和协作代码管理。
  * [BookmarkOS.com](https://bookmarkos.com) - 一体化的免费书签管理器、标签页管理器和任务管理器，可在可自定义的在线桌面中进行文件夹协作。
  * [Braid](https://www.braidchat.com/) - 专为团队设计的聊天应用。公开访问群组免费，用户、历史记录和集成不限量。此外还提供可自托管的开源版本。
  * [Calendly](https://calendly.com) - Calendly 是一款会议连接和排期工具。免费套餐为每位用户提供 1 个日历连接和无限次会议。同时提供桌面和移动应用。
  * [cally.com](https://cally.com/) - 为会议找到最合适的时间和日期。操作简单，无论小型还是大型团队都能轻松使用。
  * [cDox](https://cdox.ca) - 托管在加拿大的私有文档编辑器。可编写、排版、协作并发布文档，提供整洁的公开链接。数据绝不会被用于 AI 训练。免费套餐包含 50 MB 存储、最多 3 个公开链接，以及导出为 PDF、Word 和 Markdown 的功能。
  * [Chanty.com](https://chanty.com/) - Chanty 是 Slack 的另一个替代方案。小型团队（最多 10 人）可使用永久免费套餐，提供无限量公开和私有对话、可搜索历史记录、无限次 1:1 语音通话、无限量语音消息、10 个集成，以及每个团队 20 GB 存储。
  * [DevToolLab](https://devtoollab.com) - 在线开发者工具，可免费使用所有基础工具，支持每个工具自动保存一条记录，处理速度标准，并提供社区支持。
  * [Dexio](https://dexio.wiki) - 共享式 wiki，你所有的 AI Agent 都可读写，因此每个 Agent 都从相同的上下文开始，你可以查看它们了解的内容。页面和 Agent 数量不限，1 位用户可免费使用。
  * [Discord](https://discord.com/) - 提供公开/私密房间的聊天工具。支持 Markdown 文本、语音、视频和屏幕共享功能。无限量用户可免费使用。
  * [Dubble](https://dubble.so/) - 免费的逐步指南创建工具。可截图、记录流程并与团队协作。同时支持异步屏幕录制。
  * [Duckly](https://duckly.com/) - 与团队实时对话和协作。支持基于 IDE 的结对编程、终端共享、语音、视频和屏幕共享。小型团队可免费使用。
  * [element.io](https://element.io/) - 基于 Matrix 构建的去中心化开源通信工具。支持群聊、私信、加密文件传输、语音和视频聊天，并可轻松与其他服务集成。
  * [Enchant](https://www.enchant.com) - 全渠道客户沟通平台。免费套餐包含聊天小部件、电子邮件通讯、Link-in-bio 主页等。
  * [evernote.com](https://evernote.com/) - 信息整理工具。可分享笔记并与其他人共同协作
  * [Fibery](https://fibery.com/) - 连接式工作空间平台。单用户免费使用，最多提供 2 GB 磁盘空间。
  * [Fibo](https://fibo.dev) - 免费的在线实时 Scrum 扑克工具，面向敏捷团队，允许成员不限量参与，并可估算故事点，从而加快规划速度。
  * [Fizzy](https://www.fizzy.do/) - 基于看板的项目管理和问题跟踪平台。可创建公开看板、设置 webhooks、使用卡片盖章功能，并跟踪无限量用户。最多 1000 个项目可免费使用。
  * [flat.social](https://flat.social) - 为团队会议和聚会社交活动提供互动式可自定义空间。会议次数不限，最多 8 位并发用户免费使用。
  * [flock.com](https://flock.com) - 为团队提供更高效的沟通方式。消息、频道、用户、应用和集成均可免费且不限量使用
  * [GhostChat](https://ghostchat.dev) - 注重隐私的网站实时聊天小部件（约 15KB，无 cookies，无追踪）。免费套餐包含 1 个网站、无限量消息、内置 AI 聊天机器人（每月 25 条回复）、30 天历史记录、Gmail 线索、预设回复和推送通知。无需信用卡。
  * [GitBook](https://www.gitbook.com/) - 用于记录和整理技术知识的平台，涵盖产品文档、内部知识库和 API。个人开发者可使用免费套餐。
  * [GitDailies](https://gitdailies.com) - 提供你在 GitHub 上提交和拉取请求活动的每日报告。包含 Push 可视化、同行认可系统和自定义告警构建器。免费套餐支持无限量用户、3 个仓库和 3 个告警配置。
  * [gitter.im](https://gitter.im/) - 为 GitHub 提供聊天服务。公开和私密房间数量不限，最多 25 位用户的团队免费使用
  * [gokanban.io](https://gokanban.io) - 无需注册的看板工具，语法友好，使用便捷。免费使用，没有任何限制。
  * [Hackmd.io](https://hackmd.io/) - 实时协作和 Markdown 格式文档/文件编写工具。类似于 Google Docs，但面向 Markdown 文件。"笔记"数量可免费不限量使用，但私有笔记和模板的协作者（受邀者）数量[会受到限制](https://hackmd.io/pricing)。
  * [Huly](https://huly.io/) - 一体化项目管理平台（Linear、Jira、Slack、Notion、Motion 的替代方案），提供无限量用户、每个工作空间 10GB 存储、10GB 视频（音频）流量。
  * [Keybase](https://keybase.io/) - Keybase 是 Slack 的开源免费替代方案；从家庭、社区到公司，它保障所有人的聊天和文件安全。
  * [Knocket](https://trtc.io/solutions/knocket) - 面向独立开发者和小型团队的永久免费联系层：提供面向网站和移动应用的实时聊天小部件（通过 WebView 支持 iOS/Android/Flutter/React Native）、可共享的联系页面（Linktree 风格，包含社交、预订链接和博客），以及统一的 Telegram/电子邮件收件箱。可直接从 Telegram 回复（无需仪表板）。支持会议排期、多语言、浅色/深色主题。附带开源 AI 自动回复 Agent。无广告，无席位限制。
  * [Linkinize](https://linkinize.com) - 面向团队的书签管理器，支持标记、多工作空间和协作。免费套餐包含 4 个工作空间和 10 位团队成员。
  * [Lockitbot](https://www.lockitbot.com/) - 在 Slack 中预留和锁定共享资源，例如会议室、开发环境和服务器等。最多支持 2 个免费资源
  * [meet.jit.si](https://meet.jit.si/) - 一键式视频通话和屏幕共享，完全免费
  * [MergeMe](https://mergeme.dev/) - MergeMe 将 GitHub/GitLab PRs/MRs 直接整合到 Slack 中，以 1 张持续更新的卡片显示。它会添加 CI 状态、镜像评论、@mentions、提醒等功能。最多 5 位开发者和 1 个频道映射的团队可免费使用。
  * [Miro](https://miro.com/) - 面向分布式团队的可扩展、安全、跨设备和企业级协作白板。提供免费增值套餐。
  * [Notion](https://www.notion.com/) - Notion 是一款支持 Markdown 的笔记和协作应用，集成了任务、wiki 和数据库功能。该公司将该应用描述为一款集笔记、项目管理和任务管理于一体的工作空间。除跨平台应用外，还可通过大多数网页浏览器访问。
  * [Nuclino](https://www.nuclino.com) - 面向团队所有知识、文档和笔记的轻量级协作式 wiki。免费套餐包含所有核心功能，最多 50 个项目，以及 5GB 存储。
  * [OnlineInterview.io](https://onlineinterview.io/) - 免费的代码面试平台，内置视频聊天、绘图板和在线代码编辑器，可在浏览器中编译和运行代码。只需一次点击即可创建远程面试室。
  * [paste.sh](https://paste.sh/) - 这是一个基于 JavaScript 和加密技术的简易粘贴网站。
  * [Pastefy](https://pastefy.app/) - 美观且简洁的 Pastebin，可选客户端加密、多标签页粘贴、API、带语法高亮的编辑器等。
  * [Pendulums](https://pendulums.io/) - Pendulums 是一款免费的时间跟踪工具，通过易用的界面和有价值的统计数据，帮助你更好地管理时间。
  * [Pin Feed](https://pinfeed.io/) - Pin Feed 是一款网站反馈工具，可用于在实时客户网站上评论。最多 3 个项目免费使用，每个项目提供 500 MB 存储。客户无需账号即可留下反馈。
  * [Proton Pass](https://proton.me/pass) - 密码管理器，内置电子邮件别名、双因素身份验证、共享和通行密钥功能。可通过网页、浏览器扩展、移动应用和桌面端使用。
  * [Pullflow](https://pullflow.com) - Pullflow 提供 AI 增强平台，用于跨 GitHub、Slack 和 VS Code 协作进行代码审查。
  * [Pumble](https://pumble.com) - 免费团队聊天应用。用户数量和消息历史记录不限，永久免费。
  * [Raindrop.io](https://raindrop.io) - 私密安全的书签应用，支持 macOS、Windows、Android、iOS 和 Web。免费提供无限书签和协作功能。
  * [Reezn.io](https://reezn.io/) - 面向团队的规范驱动开发工作流：将审查前移，在编写代码之前发现问题，而不是让问题堆积在代码审查阶段。随着使用逐步构建业务知识图谱，供 AI 智能体在后续功能开发中使用。免费计划：3 个席位1 个项目、每月 5 个功能。
  * [Stoat](https://stoat.chat/) - 尊重隐私的 [Discord](https://discord.com/) 开源替代品。还免费提供 Discord 的大部分专有功能。Stoat 是一款安全快速的一体化应用，100% 免费。所有功能均免费。与大多数主流聊天应用不同，它还支持插件 (官方和非官方)。
  * [Rocket.Chat](https://rocket.chat/) - 开源通信平台，具有全渠道功能、Matrix Federation、与其他应用桥接、无限消息和完整消息历史记录。
  * [ruttl.com](https://ruttl.com/) - 出色的一体化反馈工具，用于收集数字内容反馈并审查网站、PDF 和图像。
  * [通过浏览器共享屏幕](https://screensharing.net) - 免费屏幕共享工具，直接通过浏览器与协作者共享屏幕，无需下载或注册。免费使用。
  * [seafile.com](https://www.seafile.com/) - 私有或云端存储、文件共享、同步和讨论。云端版本仅提供 1 GB
  * [Sharry](https://sharry.live/) - 通过浏览器共享屏幕，无需下载或安装。适用于结对编程、演示或远程支持。免费额度：无需账户、每次会话 5 分钟、1 位观看者。
  * [SiteDots](https://sitedots.com/) - 直接在网站上分享网站项目反馈，无需模拟、画布或变通方案。提供功能完整的免费套餐。
  * [Slab](https://slab.com/) - 面向团队的现代知识管理服务。最多 10 位用户免费。
  * [slack.com](https://slack.com/) - 免费且用户数量不限，部分功能受限
  * [StatusPile](https://www.statuspile.com/) - 汇集状态页面的状态页面。可用于跟踪上游服务提供商的状态页面。
  * [Stickies](https://stickies.app/) - 用于头脑风暴、内容策展和笔记的可视化协作应用。免费提供最多 3 面墙、无限用户和 1 GB 存储空间。
  * [MeetBackdrops](https://meetbackdrops.com) - 适用于 Zoom、Microsoft Teams 和 Google Meet 视频通话的免费高清虚拟背景。提供 1,000+ 个由工作室设计的环境，无需注册。
  * [talky.io](https://talky.io/) - 免费群组视频聊天。匿名。点对点。无需插件、注册或付款
  * [Teamcamp](https://www.teamcamp.app) - 面向软件开发公司的一体化项目管理应用。
  * [Teamhood](https://teamhood.com/) - 免费的项目、任务和问题跟踪软件。支持带泳道的 Kanban 和完整的 Scrum 实现。集成时间跟踪功能。免费提供给五位用户和三个项目组合。
  * [Teamplify](https://teamplify.com) - 通过团队分析和智能每日站会改善团队开发流程。包含面向远程优先团队的全功能休假管理。最多 5 位用户的小团队免费。
  * [TeamSort](https://teamsort.world) - 免费工具，可对共享列表投票并共同为条目排名。几秒内创建排序选择投票，无需注册。
  * [Telegram](https://telegram.org/) - Telegram 面向所有需要快速、可靠消息与通话的人。企业用户和小团队可能会喜欢其大型群组、用户名、桌面应用和强大的文件共享选项。
  * [Tencent RTC](https://trtc.io/) - Tencent Real-Time Communication (TRTC) 提供群组音视频通话解决方案。首年每月免费 10,000 分钟。
  * [TimeCamp](https://www.timecamp.com/) - 用户数量不限的免费时间跟踪软件。可轻松集成 Jira、Trello、Asana 等项目管理工具。
  * [tldraw.com](https://tldraw.com) -  免费开源的白板和绘图工具，具有智能箭头、吸附、便签和 SVG 导出功能。提供多人协作编辑模式。还提供免费的官方 VS Code 扩展。
  * [transfernow](https://www.transfernow.net/) - 简单、快速且安全的文件传输和共享界面。无需强制订阅即可发送照片、视频及其他大文件。
  * [twist.com](https://twist.com) - 适合异步沟通的团队通信应用，让对话保持有序且围绕主题。提供 Free 和 Unlimited 计划。符合条件的团队可享折扣。
  * [userforge.com](https://userforge.com/) - 相互关联的在线用户画像、用户故事和上下文映射。帮助设计与开发保持同步，最多 3 个用户画像和两位协作者免费。
  * [UserNote](https://getusernote.com/) - 收集最受期待功能的用户反馈工具，免费支持最多 50 个功能想法和无限投票。
  * [Visual Debug](https://visualdebug.com) - 改善客户与开发人员沟通的可视化反馈工具
  * [Webex](https://www.webex.com/) - 视频会议服务，免费计划提供每次 40 分钟、100 位参会者的会议。
  * [Webvizio](https://webvizio.com) - 网站反馈工具、网站审查软件和错误报告工具，可直接在已上线的网站、Web 应用、图像、PDF 和设计文件上围绕任务协作，简化 Web 开发协作。
  * [whereby.com](https://whereby.com/) - 免费一键视频对话 (原名 appear.in)
  * [windmill.dev](https://windmill.dev/) - Windmill 是开源开发者平台，可通过精简的 Python 和 Typescript 脚本快速构建生产级多步骤自动化和内部应用。免费用户最多可创建和加入三个非高级工作区。
  * [wistia.com](https://wistia.com/) - 视频托管服务，提供观看者分析、高清视频分发和营销工具，帮助了解访客，支持 25 个视频并使用带 Wistia 品牌的播放器
  * [wormhol.org](https://www.wormhol.org/) - 简单易用的文件共享服务。与任意数量的用户共享无限数量的文件，单个文件最大 5GB。
  * [Wormhole](https://wormhole.app/) - 以端到端加密方式共享最大 5GB 的文件，最长保留 24 小时。对于大于 5 GB 的文件，使用点对点传输直接发送文件。
  * [zoom](https://zoom.com/) - 提供安全的视频和 Web 会议附加功能。免费计划限时 40 分钟。
  * [Zulip](https://zulip.com/) - 实时聊天工具，采用独特的类电子邮件话题串模式。免费计划包含 10,000 条消息的可搜索历史记录和最多 5 GB 文件存储空间。此外，还提供可自行托管的开源版本。
  * [RightFeature](https://rightfeature.com/) - 轻松收集客户反馈，将客户反馈转化为产品路线图。收集、确定优先级并交付真正对用户重要的功能。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="cms"></a>
## CMS

  * [Contentful](https://www.contentful.com/) - 无头 CMS。云端内容管理和分发 API。提供一个免费的 Community 空间，包含五位用户、25K 条记录、48 种内容类型和 2 个区域设置。
  * [Cosmic](https://www.cosmicjs.com/) - 无头 CMS 和 API 工具包。为开发者提供免费的个人计划。
  * [Crystallize](https://crystallize.com) - 支持电子商务的无头 PIM。内置 GraphQL API。免费版本包含无限用户、1000 个目录条目、每月 5 GB 带宽和每月 25k 次 API 调用。
  * [DatoCMS](https://www.datocms.com/) - 为小型项目提供免费套餐。DatoCMS 是基于 GraphQL 的 CMS。较低等级套餐每月提供 100k 次调用。
  * [Hygraph](https://hygraph.com/) - 为小型项目提供免费套餐。GraphQL 优先的 API。摆脱传统解决方案，转向 GraphQL 原生无头 CMS，以 API 优先方式分发全渠道内容。
  * [Prismic](https://www.prismic.io/) - 无头 CMS。提供内容管理界面，以及完全托管且可扩展的 API。Community 计划为一位用户提供无限 API 调用、文档、自定义类型、资源和区域设置。包含下一个项目所需的一切。开放内容/开源项目可获得更大的免费计划。
  * [Sanity.io](https://www.sanity.io/) - 结构化内容平台，具有开源编辑环境和实时托管数据存储。项目数量不限。每个项目免费包含无限管理员用户、三位非管理员用户、两个数据集、500K 次 API CDN 请求、10GB 带宽和 5GB 资源。
  * [Solo](https://soloist.ai) - Mozilla 提供的免费 AI 网站创建工具，只需少量简单输入即可为企业创建精美网站。免费自定义域名，无需信用卡。
  * [Squidex](https://squidex.io/) - 为小型项目提供免费套餐。API / GraphQL 优先。开源且基于事件溯源 (自动对每次更改进行版本管理)。
  * [Storyblok](https://www.storyblok.com) - 面向开发者和营销人员的无头 CMS，兼容所有现代框架。Community (免费) 套餐提供 Management API、可视化编辑器、十个来源、自定义字段类型、国际化 (语言/区域设置不限)、资源管理器 (最多 2500 个资源)、图像优化服务、搜索查询、Webhook + 每月 250GB 流量。
  * [TinaCMS](https://tina.io/) - Forestry.io 的替代品。基于 Git 的开源无头 CMS，支持 Markdown、MDX 和 JSON。基础方案免费，支持两位用户。
  * [WPJack](https://wpjack.com) - 不到 5 分钟即可在任意云上搭建 WordPress！免费套餐包含 1 台服务器、2 个站点、免费 SSL 证书和无限 cron 任务。无时间限制或到期时间，网站由你做主。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="code-generation"></a>
## 代码生成

* [Appinvento](https://appinvento.io/) - 免费无代码应用构建工具。提供自动生成的后端源代码的完整访问权限，并允许无限 API 和路由。免费计划包含三个项目和五张表。
* [DhiWise](https://www.dhiwise.com/) - 将 Figma 设计转换为动态 Flutter 和 React 应用。其代码生成技术旨在优化工作流，构建可用于生产的移动端和 Web 体验。
* [Metalama](https://www.postsharp.net/metalama) - C# 专用工具，在编译期间即时生成样板代码，保持源代码整洁。开源项目免费; 其允许商业使用的免费套餐最多包含三个切面。
* [Supermaven](https://www.supermaven.com/) - 面向 VS Code、JetBrains 和 Neovim 的高速 AI 代码补全插件。免费套餐提供无限行内补全，专注于超低延迟。
* [v0](https://v0.app/) - 由 Vercel 创建，v0 使用 shadcn/ui 和 Tailwind CSS 生成易于复制粘贴的 React 代码。免费计划包含每天 7 条消息、Design Mode 和 GitHub 同步。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="code-quality"></a>
## 代码质量

  * [beanstalkapp.com](https://beanstalkapp.com/) - 编写、审查和部署代码的完整工作流)，免费账户支持一位用户、一个仓库和 100 MB 存储空间
  * [codacy.com](https://www.codacy.com/) - 为 PHP、Python、Ruby、Java、JavaScript、Scala、CSS 和 CoffeeScript 提供自动代码审查，公共和私有仓库数量不限且免费
  * [Codeac.io](https://www.codeac.io/infrastructure-as-code.html?ref=free-for-dev) - 面向 DevOps 的自动化 Infrastructure as Code 审查工具，集成 GitHub、Bitbucket 和 GitLab (也包括自托管版本)。除标准语言外，还可分析 Ansible、Terraform、CloudFormation、Kubernetes 等。(开源免费)
  * [codecov.io](https://codecov.io/) - 代码覆盖率工具 (SaaS)，开源项目免费，并提供一个免费私有仓库
  * [CodeFactor](https://www.codefactor.io) - 面向 Git 的自动代码审查。免费版本包含无限用户、公共仓库和一个私有仓库。
  * [CodePeel](https://www.codepeel.com) - 自动审查 GitHub pull request，发现错误并创建修复 PR。无限公共和私有仓库永久免费 (每月 30 次审查)。
  * [coderabbit.ai](https://coderabbit.ai) - AI 驱动的代码审查工具，集成 GitHub/GitLab。免费套餐包含每小时 200 个文件、每小时 3 次审查和每小时 50 次对话。开源项目永久免费。
  * [CodSpeed](https://codspeed.io) - 在 CI 流水线中自动跟踪性能。借助精确且一致的指标，在部署前发现性能回退。开源项目永久免费。
  * [coveralls.io](https://coveralls.io/) - 显示测试覆盖率报告，开源项目免费
  * [deepscan.io](https://deepscan.io) - 高级静态分析工具，可自动发现 JavaScript 代码中的运行时错误，开源项目免费
  * [DeepSource](https://deepsource.com/) - DeepSource 持续分析源代码更改，发现并修复安全、性能、反模式、错误风险、文档和风格等类别的问题。原生集成 GitHub、GitLab 和 Bitbucket。
  * [DiffText](https://difftext.com) - 即时找出两段代码之间的差异。完全免费使用。
  * [eversql.com](https://www.eversql.com/) - EverSQL - 排名 #1 的数据库优化平台。自动获得有关数据库和 SQL 查询的关键洞察。
  * [gerrithub.io](https://review.gerrithub.io/) - 免费为 GitHub 仓库提供 Gerrit 代码审查
  * [goreportcard.com](https://goreportcard.com/) - Go 项目的代码质量检查，开源项目免费
  * [gtmetrix.com](https://gtmetrix.com/) - 提供报告及全面建议以优化网站
  * [HeyDeer](https://heydeer.ai/) - 为 GitHub pull request 提供 AI 代码审查。免费计划首月包含 1,000 积分，此后每月 300 积分，支持私有仓库。公共仓库审查在合理使用限制内免费。无需信用卡。
  * [holistic.dev](https://holistic.dev/) - 排名 #1 的 Postgresql 优化静态代码分析器。自动检测数据库性能、安全和架构问题的服务
  * [houndci.com](https://houndci.com/) - 在 GitHub 提交中针对代码质量发表评论，开源项目免费
  * [proofline.sh](https://proofline.sh/) - 为 GitHub pull request 提供 AI 代码审查，连接部署环境后可进行感知基础设施的检查。开放仓库永久免费，任何私有仓库只要自带 API 密钥 (BYOK) 便无需订阅。
  * [prquorum.com](https://prquorum.com) - AI 代码审查 GitHub 应用，免费为 2 个仓库提供每月 50 次审查
  * [reviewable.io](https://reviewable.io/) - 为 GitHub 仓库提供代码审查，公共或个人仓库免费。
  * [scan.coverity.com](https://scan.coverity.com/) - 为 Java、C/C++、C# 和 JavaScript 提供静态代码分析，开源项目免费
  * [scrutinizer-ci.com](https://scrutinizer-ci.com/) - 持续检查平台，开源项目免费
  * [semanticdiff.com](https://app.semanticdiff.com/) - 为 GitHub pull request 和提交提供能理解编程语言的差异比较，公共仓库免费
  * [shields.io](https://shields.io) - 为开源项目提供质量元数据徽章
  * [SonarQube Cloud](https://sonarsource.com) - 为 Java、JavaScript、C/C++、C#、VB.NET、PHP、Objective-C、Swift、Python、Groovy 及更多语言提供自动源代码分析，开源项目免费
* [tomosu.ai](https://tomosu.ai/) - 使用 0-100 的生产可靠性指数为仓库或 pull request 评分，并提供修复建议和合并结论。通过 VS Code/Cursor 插件、Web 扫描和 GitHub App PR 评论，为一个仓库 (公共或私有) 免费提供服务。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="code-search-and-browsing"></a>
## 代码搜索与浏览

  * [CodeKeep](https://codekeep.io) - 面向代码片段的 Google Keep。整理、发现和共享代码片段，具有强大的代码截图工具，提供预设模板和链接功能。
  * [libraries.io](https://libraries.io/) - 为 32 种不同的包管理器提供搜索和依赖更新通知，开源项目免费
  * [Namae](https://namae.dev/) - 在 GitHub、Gitlab、Heroku、Netlify 等各类网站上搜索，检查项目名称是否可用。
  * [tickgit.com](https://www.tickgit.com/) - 展示 `TODO` 注释 (及其他标记)，找出值得回头改进的代码部分。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="ci-and-cd"></a>
## CI 和 CD

  * [appcircle.io](https://appcircle.io) - 企业级移动 DevOps 平台，自动完成移动应用的构建、测试和发布到应用商店，缩短发布周期并提高效率。免费提供每次最长 30 分钟构建时间、每月 20 次构建和 1 个并发构建。
  * [appveyor.com](https://www.appveyor.com/) - 面向 Windows 的 CD 服务，开源项目免费
  * [bitrise.io](https://www.bitrise.io/) - 面向原生或混合移动应用的 CI/CD。每月免费提供 200 次构建、每次 10 分钟构建时间和两位团队成员。OSS 项目可获得 45 分钟构建时间、+1 并发和无限团队人数。
  * [Buildkite](https://buildkite.com) - CI Pipelines 为 3 位用户免费提供每月 5k 任务分钟。Test Analytics 免费
    开发者套餐包含每月 100k 次测试执行，开源项目可获得更多免费额度。
  * [BuildPulse](https://buildpulse.io/products/runners) - 面向 GitHub Actions、CircleCI 和 Semaphore 的更快 runner。每月免费 3,000 分钟，无需信用卡。
  * [bytebase.com](https://www.bytebase.com/) - 数据库 CI/CD 和 DevOps。20 位以下用户和十个数据库实例免费
  * [CircleCI](https://circleci.com/) - 为 GitHub、GitLab 和 BitBucket 仓库提供托管 CI/CD 服务，免费计划全面且包含所有功能。支持多种资源规格、Docker、Windows、Mac OS、ARM 执行器、本地 runner、测试拆分、Docker Layer Caching 和其他高级 CI/CD 功能。免费提供每月最多 6000 分钟执行时间、无限协作者、私有项目中 30 个并行任务，以及为开源项目提供最多 80,000 分钟免费构建时间。
  * [cirun.io](https://cirun.io) - 公共 GitHub 仓库免费
  * [codemagic.io](https://codemagic.io/) - 每月免费 500 分钟构建时间
  * [deployhq.com](https://www.deployhq.com/) - 1 个项目，每天十次部署 (每月 30 分钟构建时间)
  * [LocalOps](https://localops.co/) - 不到 30 分钟即可在 AWS/GCP/Azure 上部署应用。在任意云上搭建标准化应用环境，内置持续部署自动化和高级可观测性。免费计划允许 1 位用户和 1 个应用环境。
  * [Make](https://www.make.com/en) - 工作流自动化工具，通过 UI 连接应用并自动化工作流。支持众多应用和最流行的 API。公共 GitHub 仓库免费，免费套餐包含 100 Mb、1000 次操作和 15 分钟最小间隔。
  * [Mergify](https://mergify.com) - 面向 GitHub 的工作流自动化和合并队列 - 公共 GitHub 仓库免费
  * [Nx Cloud](https://nx.dev/ci) - Nx Cloud 通过远程缓存、跨机器分配任务，甚至自动拆分 e2e 测试运行等功能，加速 monorepo 的 CI。免费计划支持最多 30 位贡献者，包含丰厚的 150k 积分。
  * [RunMyJob](https://runmyjob.io) - 使用实时扩缩容的 Spike Instances，更智能地运行 GitHub Actions 和 GitLab CI 流水线。免费套餐包含 400 vCPU-分钟、800 GB-分钟和 10 个并发任务，使用高性能 runner (每个任务配备 12 vCPU 和 32 GB RAM)。
  * [Shipfox](https://www.shipfox.io/) - 让 GitHub Actions 运行速度提高至 2 倍，每月免费 3.000 分钟构建时间。
  * [Spacelift](https://spacelift.io/) - Infrastructure as Code 管理平台。免费计划功能：IaC 协作、Terraform 模块注册表、ChatOps 集成、通过 Open Policy Agent 实现持续资源合规、基于 SAML 2.0 的 SSO，以及访问公共 worker 池：每月最多 200 分钟
  * [Terramate](https://terramate.io/) - Terramate 是面向 Terraform、OpenTofu 和 Terragrunt 等 Infrastructure as Code (IaC) 工具的编排和管理平台。最多 2 位用户免费，包含所有功能。
  * [Stategraph](https://stategraph.com) - GitOps 优先的 Terraform 自动化，提供 pull request 驱动的工作流、通过自托管 runner 实现项目隔离，以及用于有序操作的分层运行。最多 3 位用户免费。
  * [Trigger.dev](https://trigger.dev) - 开源后台任务和 AI 智能体平台，具有持久任务、无超时限制和实时功能。免费计划包含每月 $5 计算额度、20 个并发运行、无限任务、5 位团队成员、10 个定时调度和 1 天日志保留期。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="testing"></a>
## 测试

  * [Appetize](https://appetize.io) - 直接在浏览器中使用基于云的 Android 手机 / 平板模拟器和 iPhone/iPad 模拟器测试 Android 和 iOS 应用。免费套餐包含两个并发会话，每月可使用 30 分钟。应用大小不限。
  * [Argos](https://argos-ci.com) - 面向开发者的开源可视化测试。项目数量不限，每月提供 5,000 张截图。开源项目免费。
  * [Bencher](https://bencher.dev/) - 持续基准测试工具套件，用于发现 CI 性能回退。所有公共项目免费。
  * [BugBug](https://bugbug.io/) - 面向 Web 应用的轻量级测试自动化工具。易于学习，无需编码。可在自己的计算机上免费运行无限次测试。额外支付月费还可获得云监控和 CI/CD 集成。
  * [checkbot.io](https://www.checkbot.io/) - 浏览器扩展，测试网站是否遵循 50+ 项 SEO、速度和安全最佳实践。为小型网站提供免费套餐。
  * [Checkly](https://checklyhq.com) - 面向现代 DevOps 的代码优先合成监控。以传统服务提供商的一小部分价格监控 API 和应用。由 Monitoring as Code 工作流和 Playwright 驱动。为开发者提供丰厚免费额度。
  * [CORS-Tester](https://cors-error.dev/cors-tester/) - 面向开发者和 API 测试人员的免费工具，用于检查 API 是否针对指定域名启用 CORS 并识别缺漏。提供可执行的改进建议。
  * [cypress.io](https://www.cypress.io/) - 为浏览器中运行的任何内容提供快速、简单且可靠的测试。Cypress Test Runner 始终免费且开源，没有限制。Cypress Dashboard 对开源项目免费，支持最多 5 位用户。
  * [everystep-automation.com](https://www.everystep-automation.com/) - 记录并重放浏览器中的所有操作步骤并创建脚本，选项较少的版本免费
  * [gridlastic.com](https://www.gridlastic.com/) - Selenium Grid 测试，免费计划每月最多提供 4 个同时运行的 Selenium 节点/10 次 Grid 启动/4,000 分钟测试时间
  * [katalon.com](https://katalon.com) - 提供测试平台，帮助各种规模、不同测试成熟度的团队，包含 Katalon Studio、TestOps (+ 免费 Visual Testing)、TestCloud 和 Katalon Recorder。
  * [Keploy](https://keploy.io/) - Keploy 是面向开发者的功能测试工具包。记录 API 调用可为 API 生成 E2E 测试 (KTests) 以及 mock 或 stub(KMocks)。开源项目免费。
  * [Lastest](https://lastest.cloud) - 快速交付，不破坏现有功能。提供真正值得信赖的 AI 辅助视觉验证和测试。永久免费计划：1 个项目、每月 500 runner-分钟、1 个并发运行，无需信用卡。
  * [loadmill.com](https://www.loadmill.com/) - 通过分析网络流量自动创建 API 测试和负载测试。每月可免费模拟最多 50 位并发用户，最长 60 分钟。
  * [lost-pixel.com](https://lost-pixel.com) - 为 Storybook、Ladle、Histoire story 和 Web 应用提供全面的视觉回归测试。团队成员数量不限，开源项目完全免费，每月 7,000 张快照。
  * [OpenWebhook](https://openwebhook.co) - 临时 webhook URL 和实时检查器。无需注册。事件历史记录保留在浏览器中。自定义短路径和远程转发收费。
  * [pagegym.com](https://pagegym.com) - 加载行为和页面速度分析优化工具。免费计划提供每天 10 次测试、每周 5 次实验，以及每月最多 15 GB 数据摄入量。
  * [percy.io](https://percy.io) - 为任何 Web 应用、静态站点、风格指南或组件库添加视觉测试。团队成员数量不限，提供演示应用和无限项目，每月 5,000 张快照。
  * [qase.io](https://qase.io) - 面向开发和 QA 团队的测试管理系统。管理测试用例、编排测试运行、执行测试、跟踪缺陷并衡量影响。免费套餐包含所有核心功能，提供 500MB 附件空间和最多 3 位用户。
  * [Repeato](https://repeato.app/) - 基于计算机视觉和 AI 构建的无代码移动应用测试自动化工具。
    支持原生应用、flutter、react-native、web、ionic 等众多应用框架。免费计划限于 iOS 和 Android 各 10 个测试，但包含付费计划的大多数功能，包括无限次测试运行。
  * [Requestly](https://requestly.com/) - 用于拦截、重定向和模拟 HTTP 请求的开源 Chrome 扩展。
    提供 [Debugger](https://requestly.com/products/web-debugger/)、[Mock Server](https://requestly.com/products/mock-server/)、[API Client](https://requestly.com/products/api-client/) 和 [Session Recording](https://requestly.com/products/session-book/)。重定向 URL、修改 HTTP 标头、模拟 API、注入自定义 JS、修改 GraphQL 请求、生成 Mock API 端点，以及记录包含网络和控制台日志的会话。免费套餐最多可创建 10 条规则。开源项目免费。
  * [示例文件](https://mzeeshan.me/tools/sample-files) - 汇集视频、音频、文档和归档格式的免费测试文件，适用于测试和 QA。
  * [seotest.me](https://seotest.me/) - 免费的页面 SEO 网站测试工具。每天免费抓取 10 次网站。提供实用的 SEO 学习资源和建议，帮助任何技术构建的网站改善页面 SEO 效果。
  * [Sherlo](https://sherlo.io) - 面向 React Native 应用的视觉回归测试。免费计划：每月 1,000 张快照，支持 iOS 和 Android 模拟器。
  * [snippets.uilicious.com](https://snippets.uilicious.com) - 类似 CodePen，但用于跨浏览器测试。UI-licious 可让你像编写用户故事一样编写测试，并提供免费平台 UI-licious Snippets，无需注册即可在 Chrome 上运行无限次测试，每次最长 3 分钟。发现错误？可复制测试的唯一 URL，向开发者准确展示如何复现错误。
  * [SSR (服务器端渲染) 检查器](https://www.crawlably.com/ssr-checker/) - 通过直观比较页面的服务器渲染版本与常规版本，检查任意 URL 的 SSR (服务器端渲染)。
  * [stateofpixel](https://stateofpixel.com) - 在合并前发现 UI 回归。CI 使用 Playwright、Storybook 或任何可输出 PNG 的工具截图，由人员在 pull request 上批准每项更改。开源且可自行托管。最多 10 GB 免费。
  * [testingbot.com](https://testingbot.com/) - Selenium 浏览器和设备测试，[开源项目免费](https://testingbot.com/open-source)
  * [Testspace.com](https://testspace.com/) - 用于发布自动化测试结果的仪表板，以及通过 GitHub 将手动测试作为代码实现的框架。该服务[对开源项目免费](https://github.com/marketplace/testspace-com)，每月提供 450 个结果额度。
  * [tesults.com](https://www.tesults.com) - 测试结果报告、发布记录和测试用例管理，为 AI 智能体提供 MCP server。免费计划包含无限用户、5 个目标、每次运行最多 100 个测试用例和 30 天结果历史记录。开源项目可免费使用 Standard 计划。
  * [UI Verify](https://uiverify.ai) - 为编码智能体构建的 Storybook、Playwright 和 Vitest 视觉回归测试。每月免费 10,000 张快照，无需信用卡。开源项目每月 50,000 张。
  * [UseWebhook.com](https://usewebhook.com) - 在浏览器中捕获和检查 webhook。转发至 localhost，或从历史记录重放。免费使用。
  * [Vaadin](https://vaadin.com) - 使用 Java 或 TypeScript 构建可扩展 UI，借助集成工具、组件和设计系统加快迭代、改善设计并简化开发过程。项目数量不限，提供五年免费维护。
  * [VibeView](https://vibeview.io) - 基于浏览器的 iOS、Android、Apple TV 和 Android TV 模拟器，可根据录制流程或自然语言指令进行 AI 驱动的测试自动化。免费套餐包含两个并发会话和每月 30 分钟流式传输。自带 API 密钥可绕过所含 AI 使用额度的限制。
  * [webhook.site](https://webhook.site) - 使用自定义 URL 验证 webhook、出站 HTTP 请求或电子邮件。始终免费提供临时 URL 和电子邮件地址。
  * [websitepulse.com](https://www.websitepulse.com/tools/) - 各类免费网络和服务器工具。
  * [kogiQA](https://kogiqa.com) - 无需选择器即可运行的 Web UI 自动化工具。每位开发者每月可免费获得 500 次操作。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="security-and-pki"></a>
## 安全与 PKI

  * [aikido.dev](https://www.aikido.dev) - 一体化应用安全平台，覆盖 SCA、SAST、CSPM、DAST、Secrets、IaC、恶意软件、容器扫描、EOL 等。免费计划包含两位用户，可扫描 10 个仓库、1 个云、2 个容器和 1 个域名。
  * [CertAvert](https://certavert.com/monitoring) - 监控任意端口上的 SSL/TLS 证书，检查到期、证书链问题、吊销和主机不匹配。免费监控 15 个域名，通过电子邮件、Slack 或 Discord 接收到期通知。注册无需信用卡。
  * [CertKit](https://www.certkit.io/certificate-management) - 管理 SSL 证书签发、续期和监控。搜索 Certificate Transparency 日志。测试版结束后，3 个证书和 1 位用户免费。
  * [CertObserver CT Search](https://certobserver.com/ct-search) - 查找 Certificate Transparency 日志中记录的公共 SSL/TLS 证书。CT 搜索免费，但 CT 监控收费。
  * [CertPost](https://www.certpost.ai) - 实时监控端口 443 或自定义端口 (SMTP/IMAP) 上的 SSL/TLS 证书。读取网络连接中实际提供的证书，执行完整证书链验证，并在到期前通过电子邮件或 webhook 发出提醒。免费套餐包含永久监控 3 个证书。
  * [Chainguard](https://www.chainguard.dev/) - 加固的精简容器镜像及软件供应链安全平台。Starter 计划免费，无需信用卡：每月包含五位用户、五个容器镜像、50,000 次依赖拉取和 100 GB 制品存储空间。
  * [Corgea](https://corgea.com/) - 免费自主安全平台，可在 +20 种语言和框架中发现、验证并修复不安全的代码和软件包。免费计划包含 1 位用户和 2 个仓库。
  * [crypteron.com](https://www.crypteron.com/) - 云优先且对开发者友好的安全平台，防止 .NET 和 Java 应用中的数据泄露
  * [CyberChef](https://gchq.github.io/CyberChef/) - 简单直观的 Web 应用，可分析和解码/编码数据，无需使用复杂工具或编程语言。如同密码学和加密领域的瑞士军刀。所有功能均可免费无限使用。开源，可自行托管。
  * [CyberShield Studio](https://cybershieldstudio.com/) - 面向电商商店运营者和开发者的安全监控。每周扫描 JavaScript 更改或注入、未经同意的跟踪、安全标头设置，以及存在漏洞的客户端库和 WordPress 插件。免费计划监控 1 家商店 (首页 + 结账路径)，保留 30 天历史记录。无需信用卡。
  * [DJ Checkup](https://djcheckup.com) - 使用此免费自动检查工具扫描 Django 站点的安全漏洞。由 Pony Checkup 站点 fork 而来。
  * [Doppler](https://doppler.com/) - 用于应用密钥和配置的通用 Secrets Manager，支持同步到各种云服务提供商。五位用户免费，提供基本访问控制。
  * [Dotenv](https://dotenv.org/) - 快速安全地同步 .env 文件。停止通过 Slack 和电子邮件等不安全渠道共享 .env 文件，再也不会丢失重要的 .env 文件。最多 3 位团队成员免费。
  * [GitGuardian](https://www.gitguardian.com) - 通过自动密钥检测和修复，避免源代码中包含密钥。扫描 git 仓库中的 350+ 类密钥和敏感文件 - 个人及不超过 25 位开发者的团队免费。
  * [HasMySecretLeaked](https://gitguardian.com/hasmysecretleaked) - 免费搜索公共 GitHub 仓库、gist、issue 和评论中 20 百万个已泄露密钥
  * [Have I been pwned?](https://haveibeenpwned.com) - 用于获取数据泄露信息的 REST API。
  * [HimitsuShell](https://himitsushell.com) - shell 脚本 DRM 编译器，使用嵌入式 shell 解释器和反调试技术将 shell 脚本转换为混淆的二进制文件 (shc 的替代品)。免费 Web 版本，使用不限。
  * [hostedscan.com](https://hostedscan.com) - 面向 Web 应用、服务器和网络的在线漏洞扫描器。每月免费扫描十次。
  * [Infisical](https://infisical.com/) - 开源平台，可在团队和基础设施中管理开发者密钥：从本地开发到预发布/生产环境的第三方服务均适用。最多 5 位开发者免费。
  * [inspect.software](https://inspect.software/) - 自动化开源仓库审计的公开记录：涵盖安全态势、可维护性、依赖健康状况和恶意软件包检查，提供版本化方法和评级徽章。免费套餐：完整访问所有已发布报告，自动覆盖超过公众关注门槛的仓库 (≥500 stars、≥50 forks，或组织所有且 ≥250 stars)，可嵌入徽章，以及为低于门槛的仓库提供 100 初始积分 (5 次检查)。
  * [Internet.nl](https://internet.nl) - 测试 IPv6、DNSSEC、HTTPS、DMARC、STARTTLS 和 DANE 等现代 Internet 标准
  * [IntoDNS.ai](https://intodns.ai) - DNS 和电子邮件安全分析器，检查 SPF、DKIM、DMARC、DNSSEC、BIMI、MTA-STS 和 40+ 个黑名单，提供 AI 驱动的解释和修复建议。100% 免费，无需注册。
  * [letsencrypt.org](https://letsencrypt.org/) - 免费 SSL 证书颁发机构，证书受所有主流浏览器信任
  * [meterian.io](https://www.meterian.io/) - 监控 Java、Javascript、.NET、Scala、Ruby 和 NodeJS 项目依赖中的安全漏洞。一个私有项目免费，开源项目数量不限。
  * [Mozilla Observatory](https://observatory.mozilla.org/) - 发现并修复站点中的安全漏洞。
  * [Otterwatch](https://otterwatch.dev/) - 每日 SSL/TLS 证书监控：到期提醒 (30/7/1 天)、证书链和 OCSP 吊销检查，以及 Certificate Transparency 签发历史记录。5 个域名永久免费，无需信用卡。
  * [pkgscan.dev](https://pkgscan.dev) - 面向 npm、PyPI、VS Code 扩展、Cargo、Maven、NuGet、RubyGems、Go 和 AI 智能体技能的多引擎供应链扫描器。检查恶意软件和已知漏洞，包括无需上传的哈希查询。免费套餐：每月 5 次扫描，提供完整结果。
  * [Protectumus](https://protectumus.com) - 免费网站安全检查、网站防病毒和面向 PHP 的服务器防火墙 (WAF)。免费套餐为注册用户提供电子邮件通知。
  * [Public Cloud Threat Intelligence](https://cloudintel.himanshuanand.com/) - 针对公共云基础设施的高置信度失陷指标(IOC)，部分内容可在 github (https://github.com/unknownhad/AWSAttacks) 上获取。完整列表通过 API 提供
  * [Safety](https://www.getsafety.com/) - 面向 Python、JavaScript 和 Docker 依赖的软件供应链安全服务。免费计划为单个用户提供一个代码库和每月 100 次扫描，仅限非商业用途。
  * [qualys.com](https://www.qualys.com/community-edition) - 发现 Web 应用漏洞，审计 OWASP 风险
  * [SikkerKey](https://sikkerkey.com) - 基于机器身份验证的密钥管理器，免费包含 2 个项目、2 台完成引导配置的机器、20 个密钥和 7 天审计日志保留期。
  * [Smart Grow Vault](https://vault.smart-grow.app/) - 管理环境变量和密钥的安全企业级平台。免费套餐包含最多 3 个应用，每个项目 150 个密钥。
  * [Socket](https://socket.dev) - 为独立开发者、小团队和开源项目提供免费供应链安全服务。包含免费应用和防火墙 CLI 工具，保护代码免受存在漏洞和恶意依赖的影响。可检测 70+ 项供应链风险指标。
  * [ssllabs.com](https://www.ssllabs.com/ssltest/) - 深入分析任意 SSL Web 服务器的配置
  * [SubdomainWatch](https://www.subdomainwatch.com/) - 攻击面监控和 CI/CD 接管防护。提供免费独立 DNS 扫描器、支持 SARIF 导出的 GitHub Action，以及持续资产监控套餐。
  * [Sucuri SiteCheck](https://sitecheck.sucuri.net) - 免费网站安全检查和恶意软件扫描器
  * [TestTLS.com](https://testtls.com) - 测试 SSL/TLS 服务的服务器安全配置、证书、证书链等。不限于 HTTPS。
  * [Topscan.me](https://topscan.me/free-plan) - SaaS 漏洞扫描平台。免费：每周对一台主机执行完整基础设施扫描，对其周边所有内容执行发现和攻击面分析，一个仓库、一位用户，提供附带修复方案的发现结果和安全评分。
  * [tridentstack.com](https://tridentstack.com) - 面向 Windows、macOS 和 Linux 端点的补丁、漏洞和合规管理。最多 200 个端点永久免费，包含全部功能，无需信用卡。
  * [Virgil Security](https://virgilsecurity.com/) - 为数字解决方案实现端到端加密、数据库保护、IoT 安全等功能的工具和服务。最多 250 位用户的应用免费。
  * [semgrep](https://semgrep.dev) - 使用 SAST 和 SCA 扫描代码中的安全问题和存在漏洞的依赖。免费套餐包含最多 10 位贡献者和 10 个私有仓库 (公共仓库数量不限)。
  * [SnapEnv](https://snapenv.io/) - 面向开发团队的安全环境变量管理器。提供 AES-256-GCM 静态加密、CLI、Kubernetes operator 和审计日志。免费计划永久包含 3 个项目、3 位成员，以及每个项目 3 个环境。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="authentication-authorization-and-user-management"></a>
## 身份验证、授权与用户管理

  * [360username](https://360username.com/) - 免费工具，可在 90+ 个社交平台搜索用户名，查找匹配的个人资料。
  * [Aserto](https://www.aserto.com) - 为应用和 API 提供细粒度授权即服务。最多 1000 MAU 和 100 个授权器实例免费。
  * [asgardeo.io](https://wso2.com/asgardeo) - 无缝集成 SSO、MFA、无密码身份验证等功能。包含前端和后端应用 SDK。最多 1000 MAU 和五个身份提供商免费。
  * [Auth0](https://auth0.com/) - 托管式 SSO。免费计划包含 25,000 MAU、无限社交连接、自定义域名等。
  * [Authgear](https://www.authgear.com) - 几分钟内为应用添加无密码身份验证、OTP、2FA 和 SSO。包含所有前端界面。最多 5000 MAU 免费。
  * [Authress](https://authress.io/) - 身份验证登录与访问控制，为任何项目提供无限身份提供商。支持 Facebook、Google、Twitter 等。前 1000 次 API 调用免费。
  * [Authy](https://authy.com) - 支持多设备及备份的双因素身份验证 (2FA)。可直接替代 Google Authenticator。最多 100 次成功身份验证免费。
  * [Cerbos Hub](https://www.cerbos.dev/product-cerbos-hub) - 完整的授权管理系统，用于编写、测试和部署访问策略。提供细粒度授权和访问控制，最多 100 个月活跃主体免费。
  * [Clerk](https://clerk.com) - 用户管理、身份验证、2FA/MFA，以及用于登录、注册、用户资料等的预构建 UI 组件。免费计划包含无限应用、每个应用 50,000 MRU 上限、3 个仪表板席位等。
  * [Cloud-IAM](https://www.cloud-iam.com/) - Keycloak 身份和访问管理即服务。最多 100 位用户和一个 realm 免费。
  * [Descope](https://www.descope.com/) - 高度可定制的 AuthN 流程，同时提供无代码和 API/SDK 方式，每月免费 7,500 位活跃用户、50 个租户 (最多 5 个 SAML/SSO 租户)。
  * [duo.com](https://duo.com/) - 用于网站或应用的双因素身份验证 (2FA)。十位用户免费，包含所有身份验证方法、无限使用、集成和硬件令牌。
  * [Frontegg](https://frontegg.com) - 面向 B2B SaaS 的客户身份服务：身份验证、SSO/SCIM、MFA、RBAC 和多租户用户管理。免费计划包含 7,500 MAU
  * [Kinde](https://kinde.com/) - 简单可靠的身份验证，几分钟内即可集成到产品中。提供入门所需的一切，包含 7,500 免费 MAU。
  * [logintc.com](https://www.logintc.com/) - 通过推送通知进行双因素身份验证 (2FA)，十位用户免费，支持 VPN、网站和 SSH
  * [Logto](https://logto.io/) - 开发、保护和管理产品的用户身份，同时支持身份验证和授权。最多 5,000 MAU 免费，并提供开源自托管选项。
  * [MojoAuth](https://mojoauth.com/) - MojoAuth 可让你在几分钟内为 Web、移动端或任何应用轻松实现无密码身份验证。
  * [Okta](https://developer.okta.com/signup/) - 用户管理、身份验证和授权。最多 100 位月活跃用户免费。
  * [Ory](https://ory.sh/) - AuthN/AuthZ/OAuth2.0/Zero Trust 托管安全平台。开发者账户永久免费，包含全部安全功能、无限团队成员、200 位日活跃用户和每月 25k 次权限检查。
  * [Permit.io](https://permit.io) - 授权即服务提供商平台，为可扩展微服务提供 RBAC、ABAC 和 ReBAC，支持实时更新和无代码策略 UI。免费套餐包含 1000 位月活跃用户。
  * [Phase Two](https://phasetwo.io) - Keycloak 开源身份和访问管理。免费 realm 支持最多 1000 位用户和最多 10 个 SSO 连接，采用 Phase Two 增强版 Keycloak 容器，其中包含 [Organization](https://phasetwo.io/product/organizations/) 扩展。
  * [PropelAuth](https://propelauth.com) - 只需几行代码即可立即向任何规模的公司销售产品，最多 200 位用户和 10k 封事务性电子邮件免费 (带品牌水印："Powered by PropelAuth")。
  * [Scalekit](https://scalekit.com) - 面向 B2B SaaS 的企业 SSO (SAML、OIDC)、SCIM 配置和社交登录。免费套餐包含 1 百万 MAU、100 个组织、1 个 SSO 连接和 1 个 SCIM 连接。
  * [Hexclave](https://stack-auth.com) - 好用的开源身份验证。对开发者极其友好的解决方案，只需五分钟即可上手。可免费自行托管，也提供托管 SaaS 版本，包含 10k 免费月活跃用户。
  * [Stytch](https://www.stytch.com/) - 提供身份验证和欺诈防范 API 与 SDK 的一体化平台。免费计划包含 10,000 位月活跃用户、无限组织、5 个 SSO 或 SCIM 连接和 1,000 个 M2M 令牌。
  * [SuperTokens](https://supertokens.com/) - 原生集成到应用中的开源用户身份验证，可快速上手，同时掌控用户和开发者体验。最多 5000 MAU 免费。
  * [Unkey](https://www.unkey.com/) - 开源 API 密钥管理和速率限制平台。每月最多 100,000 次请求和 100 个活跃 API 密钥免费，可完整使用密钥创建、吊销和速率限制功能。
  * [WorkOS](https://workos.com/) - 为最多 1 百万 MAU 免费提供用户管理和身份验证。支持电子邮件 + 密码、社交身份验证、Magic Auth、MFA 等。
  * [ZITADEL Cloud](https://zitadel.com) - 开箱即用的用户和访问管理，支持多租户 (B2B) 使用场景。最多 25,000 次已认证请求免费，包含所有安全功能 (OTP、无密码、策略等均无付费限制)。


**[⬆️ 返回顶部](#table-of-contents)**

<a id="mobile-app-distribution-and-feedback"></a>
## 移动应用分发与反馈

  * [Appho.st](https://appho.st) - 移动应用托管平台。免费计划包含五个应用、每月 50 次下载和最大 100 MB 文件大小。
  * [BetaLobby](https://betalobby.com) - 面向 Android 开发者的封闭测试平台，可向由 16 位开发者组成的团队分发预发布 Google Play 构建，验证安装，并跟踪连续 14 天的每日签到，以满足 12 位测试者的正式发布要求。免费，无付费计划。
  * [Diawi](https://www.diawi.com) - 将 iOS 和 Android 应用直接部署到设备。免费计划：应用上传、密码保护链接、1 天有效期、十次安装。
  * [GetUpdraft](https://www.getupdraft.com) - 分发移动应用以进行测试。免费计划包含一个应用项目、三个应用版本、500 MB 存储空间，以及每月 100 次应用安装。
  * [InstallOnAir](https://www.installonair.com) - 通过无线方式分发 iOS 和 Android 应用。免费计划：无限上传、私有链接，访客有效期 2 天，注册用户有效期 60 天。
  * [Loadly](https://loadly.io) - iOS 和 Android 测试版应用分发服务，完全免费，提供无限下载、高速下载和无限上传。
  * [DistApp](https://distapp.app) - 管理和分发 Android、iOS 和桌面应用。适合测试人员或自行分发。可免费试用 2 个应用、1 个组织、100 MB 存储空间和无限下载，也可自行托管。
  * [WishKit](https://www.wishkit.io) - 面向 iOS 和 Web 应用的应用内功能请求与反馈看板，用户可提交功能并投票。永久免费计划，无需信用卡：1 个项目、iOS 和 Web SDK、无限用户，显示前 5 个功能请求。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="management-system"></a>
## 管理系统

  * [bitnami.com](https://bitnami.com/) - 在 IaaS 上部署预配置应用。免费管理 1 个 AWS micro 实例
  * [Esper](https://esper.io) - 为 Android 设备提供采用 DevOps 的 MDM 和 MAM。一百台设备免费，包含一个用户许可证和 25 MB 应用存储空间。
  * [jamf.com](https://www.jamf.com/) -  面向 iPad、iPhone 和 Mac 的设备管理，三台设备免费
  * [Miradore](https://miradore.com) - 设备管理服务。掌握设备群的最新状态，免费保护无限设备。免费计划提供基本功能。
  * [ploi.io](https://ploi.io/) - 服务器管理工具，可轻松管理和部署服务器及站点。一台服务器免费。
  * [runcloud.io](https://runcloud.io/) - 主要面向 PHP 项目的服务器管理。最多 1 台服务器免费。
  * [serveravatar.com](https://serveravatar.com) - 通过自动配置管理和监控基于 PHP 的 Web 服务器。一台服务器免费。
  * [xcloud.host](https://xcloud.host) - 界面友好的服务器管理和部署平台。为一台服务器提供免费套餐。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="messaging-and-streaming"></a>
## 消息与流式传输

  * [Ably](https://www.ably.com/) - 实时消息服务，提供在线状态、持久化和可靠送达。免费计划包含每月 3m 条消息、100 个峰值连接和 100 个峰值频道。
  * [cloudamqp.com](https://www.cloudamqp.com/) - RabbitMQ 即服务。Little Lemur 计划：每月最多 1 百万条消息、最多 20 个并发连接、最多 100 个队列、最多 10,000 条排队消息，以及分布在不同 AZ 的多个节点
  * [courier.com](https://www.courier.com/) - 通过单一 API 支持推送、应用内、电子邮件、聊天、SMS 等消息渠道，提供模板管理等功能。免费计划包含每月 10,000 条消息。
  * [EMQX Serverless](https://www.emqx.com/en/cloud/serverless-mqtt) - 可在几秒内获得的可扩展且安全的 Serverless MQTT broker。每月 1M 会话分钟永久免费 (无需信用卡)。
  * [Engage](https://engage.so/) - 面向 SaaS 的一体化客户互动和自动化工具 (电子邮件、推送、SMS、产品导览、横幅等)。每月最多 1,000 位活跃用户免费。
  * [GravEx Chat](https://chat.gravex.app/en/) - 免费聊天 SDK，适用于 Web、Android、iOS 等任何客户端。创建 API 密钥，将其与 [llms.txt](https://chat.gravex.app/en/llms.txt) 交给自己的 Agent(Claude、Codex...)，即可为服务配备即时通信功能。就是这么简单。
  * [HiveMQ](https://www.hivemq.com/mqtt-cloud-broker/) - 将 MQTT 设备连接到云原生 IoT Messaging Broker。最多连接 100 台设备永久免费 (无需信用卡)。
  * [httpSMS](https://httpsms.com) - 将 Android 手机作为 SMS 网关发送和接收短信。每月最多免费发送和接收 200 条消息。
  * [knock.app](https://knock.app) - 面向开发者的通知基础设施。通过单次 API 调用向应用内、电子邮件、SMS、Slack 和推送等多个渠道发送消息。免费计划包含每月 10,000 条消息。
  * [notifysphere.net](https://notifysphere.net/) - 面向 SaaS 的一体化客户互动和自动化工具 (推送通知、WhatsApp 消息、帮助台、跟踪链接和事件跟踪)。每月最多 1,000 位活跃用户免费。
  * [Novu.co](https://novu.co) - 面向开发者的开源通知基础设施。通过简单组件和 API 在一处管理所有通信渠道：电子邮件、SMS、直接消息、应用内和推送。免费计划包含每月 30,000 条通知，保留 90 天。
  * [ntail.io](https://ntail.io/) - Serverless Apache Kafka 流式传输服务。免费计划包含 200 KiB/s 输入、400 KiB/s 输出、1 天保留期和最多 10 个 topic。无需信用卡，无时间限制。
  * [Pingram.io](https://www.pingram.io/) - 5 分钟搭建通信基础设施。免费套餐包含：100 条 SMS 和通话、3000 封电子邮件、推送、Slack、MS Teams、WhatsApp 等。
  * [Pocket Alert](https://pocketalert.app) - 向 iOS 和 Android 设备发送推送通知。通过 API 或 Webhook 轻松集成，完全掌控提醒。免费计划：每天向 1 台设备和 1 个应用发送 50 条消息。
  * [pubnub.com](https://www.pubnub.com/) - 为 Swift、Kotlin 和 React 提供消息功能，每月 1 百万次事务。每次事务可包含多条消息。
  * [pusher.com](https://pusher.com/) - 实时消息服务。最多 100 个同时连接和每天 200,000 条消息免费
  * [scaledrone.com](https://www.scaledrone.com/) - 实时消息服务。最多 20 个同时连接和每天 100,000 个事件免费
  * [SMSGate](https://sms-gate.app) - 适用于 Android™ 的 SMS 网关，可通过云路由使用设备发送和接收 SMS 消息。云服务完全免费 (建议每天使用超过 10,000 条消息时进行通知，以维持所有用户的服务质量)。
  * [SuprSend](https://www.suprsend.com/) - SuprSend 是采用 API 优先方式简化产品通知的通知基础设施。通过单一通知 API 在多个渠道创建并发送事务性、cron 定时和互动通知。免费计划每月提供 10,000 条通知，包含摘要、批处理、多渠道、偏好、租户、广播等不同工作流节点。
  * [synadia.com](https://synadia.com/ngs) - 作为服务提供的 [NATS.io](https://nats.io)。覆盖全球、AWS、GCP 和 Azure。永久免费，消息大小为 4k，支持 50 个活跃连接，每月 5GB 数据。
  * [webpushr](https://www.webpushr.com/) - Web 推送通知 - 最多 10k 名订阅者免费，推送通知不限量，支持浏览器内消息
  * [vask](https://vask.dev) - 兼容 Pusher 的实时消息服务。Dev 层级仅限本地开发使用，免费提供 100 个并发连接、1,000,000 次广播/月、不限量客户端事件以及 32kb 消息大小。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="log-management"></a>
## 日志管理

  * [bugfender.com](https://bugfender.com/) - 每天最多 100k 行日志免费，保留 24 小时
  * [log.dog](https://log.dog/) - LogDog 是带有 Web 界面的远程调试/日志 SDK (iOS 和 Android)。实时捕获所有日志、请求和事件，并支持拦截。每月最多 100MB 日志免费
  * [logflare.app](https://logflare.app/) - 每个应用每月最多 12,960,000 条记录免费，保留 3 天
  * [Better Stack Logs](https://betterstack.com/log-management) - 基于 ClickHouse、兼容 SQL 的日志管理。免费方案包含 3 GB 日志，保留三天。
  * [logzab.com](https://logzab.com/) - 审计追踪管理系统。每月免费提供 1,000 条用户活动日志，保留 1 个月，最多支持 5 个项目。
  * [ManageEngine Log360 Cloud](https://www.manageengine.com/cloud-siem/) - 由 Manage Engine 提供的日志管理服务。免费方案提供 50 GB 存储空间，存储保留 15 天，可搜索 7 天的数据。
  * [openobserve.ai](https://openobserve.ai/) - 每月免费摄取 200 GB 数据，保留 15 天
  * [Smart Grow Logs](https://logs.smart-grow.app/) - 集中式日志管理平台，提供端到端加密、实时告警和多平台 SDK。免费层级每天最多包含 3.000 条日志。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="translation-management"></a>
## 翻译管理

  * [AutoLocalise.com](https://www.autolocalise.com/) - 无需管理翻译文件即可即时本地化。每月最多 10,000 个字符免费，语言数量不限。
  * [crowdin.com](https://crowdin.com/) - 为开源项目提供不限量的项目、字符串和协作者
  * [免费 PO 编辑器](https://pofile.net/free-po-editor) - 对所有人免费
  * [Lingo.dev](https://lingo.dev) - 用于 Web 和移动端本地化的开源 AI 驱动 CLI。可自带 LLM，或通过 Lingo.dev 托管的本地化引擎每月免费使用 10,000 个单词。
  * [lingohub.com](https://lingohub.com/) - 最多 3 名用户免费，对开源项目始终免费
  * [Localhero.ai](https://localhero.ai) - 每次 pull request 都自动进行符合品牌风格的翻译，配有术语表和翻译记忆。免费支持 1 个项目，每月 250 翻译额度 (~4,000 个单词)。
  * [localazy.com](https://localazy.com) - 免费提供 1000 个源语言字符串，语言和贡献者数量不限，为初创企业和开源项目提供优惠
  * [Localit](https://localit.io) - 快速、对开发者友好的本地化平台，提供无缝且免费的 GitHub/GitLab 集成、AI 辅助翻译和人工翻译，以及慷慨的免费方案 (包含 2 名用户、500 个键和不限量项目)。
  * [localizely.com](https://localizely.com/) - 对开源项目免费
  * [Loco](https://localise.biz/) - 最多 2000 条翻译免费，译员数量不限，每个项目十种语言，每个项目 1000 个可翻译资源
  * [POEditor](https://poeditor.com/) - 最多 1000 个字符串免费
  * [SimpleLocalize](https://simplelocalize.io/) - 最多 100 个翻译键免费，字符串和语言数量不限，为初创企业提供优惠
  * [Texterify](https://texterify.com/) - 单个用户免费
  * [Tolgee](https://tolgee.io) - 提供翻译数量有限的免费 SaaS 服务，以及永久免费的自托管版本
  * [transifex.com](https://www.transifex.com/) - 对开源项目免费

**[⬆️ 返回顶部](#table-of-contents)**

<a id="monitoring"></a>
## 监控

  * [12happy](https://www.12hpy.com/) - 免费的在线状态监控服务，为你的产品提供状态页。提供 iOS 和 Android 应用，通过 Slack、Telegram 和电子邮件发送通知。支持多个监测地点。免费方案包含 50 个监控项，每 5 分钟检查一次。
  * [Uptimeify](https://uptimeify.io/status-pages) - 永久免费的状态页，包含自定义域名、订阅者 (邮件、slack、teams、webhook 和 rss) 以及带事后复盘的维护功能。完全托管在欧盟境内。 
  * [Pingzen](https://pingzen.dev) - 免费的在线状态和 API 监控，最多支持 55 个监控项，检查间隔为 1 分钟，提供即时告警。
  * [Pingzo](https://www.pingzoapp.com) - 免费层级提供 1 个在线状态/API 监控项，检查间隔为 15 分钟，并提供即时电子邮件告警。
  * [Accesserty Pulse](https://accesserty.com/en/pulse) - Accesserty Pulse 监控运行中网站的交互信号和可检测的无障碍风险。为所有人提供免费方案和 14 天 Pro 试用。
  * [AlertKick](https://www.alertkick.com) - 将服务器安全 (适用于 Linux 的 eBPF 代理)、在线状态监控、值班告警/状态页集于一体。免费层级包含 10 个在线状态监控项及心跳检测，检查间隔为 5 分钟，保留 7 天。
  * [assertible.com](https://assertible.com) - 自动化 API 测试和监控。为团队和个人提供免费方案。
  * [Better Stack](https://betterstack.com/better-uptime) - 将在线状态监控、事件管理、值班排班/告警和状态页集于一体。免费方案包含十个监控项，检查频率为 3 分钟，并提供状态页。
  * [bleemeo.com](https://bleemeo.com) - 免费支持 3 台服务器、5 个在线状态监控项，用户、仪表板和告警规则数量不限。
  * [checklyhq.com](https://checklyhq.com) - 面向开发者的开源 E2E / 合成监控和深度 API 监控。免费方案包含一名用户、10k 次 API 和网络检查 / 1.5k 次浏览器检查运行。
  * [Checkmeup](https://checkmeup.net)  - Cron、在线状态、SSL、域名、端口和 DNS 监控，配有状态页。免费提供 10 个监控项，每 5 分钟检查一次，无需信用卡。
  * [Core Web Vitals History](https://punits.dev/core-web-vitals-historical/) - 查询某个 URL 或网站的 Core Web Vitals 历史记录。
  * [cronalive.com](https://cronalive.com) - 为 cron 任务提供心跳监控，以及 HTTP 在线状态和 TLS 到期检查，并提供可从调度器创建检查项的 Laravel 软件包。免费层级包含 10 个检查项，HTTP 检查间隔最低为 5 分钟，历史记录保留 30 天，每月 50k 次 ping。
  * [cronitor.io](https://cronitor.io/) - 为 cron 任务、网站、API 等提供性能洞察和在线状态监控。免费层级包含五个监控项。
  * [watchcron.com](https://watchcron.com) - 带有心跳 ping 和告警的 Cron 任务监控。免费层级最多包含 5 个监控项和电子邮件通知。
  * [datadoghq.com](https://www.datadoghq.com/) - 最多 5 个节点免费
  * [DeadBro](https://www.deadbro.com) - 按请求计价的 Rails APM：实时追踪、慢 SQL、N+1 检测和错误追踪。永久免费，每月 50k 次请求，保留 7 天，支持 1 个应用、1 个在线状态检查及电子邮件告警。无需信用卡。
  * [deadmanssnitch.com](https://deadmanssnitch.com/) - cron 任务监控。免费提供一个 snitch (监控项)，推荐他人注册可获得更多
  * [downtimemonkey.com](https://downtimemonkey.com/) - 60 个在线状态监控项，检查间隔为 5 分钟。支持电子邮件、Slack 告警。
  * [drumbeats.io](https://drumbeats.io/) - Cron、心跳和在线状态监控，配有事件管理和状态页。最多 50 个监控项免费，检查间隔为 1 分钟，团队席位不限。
  * [economize.cloud](https://economize.cloud) - Economize 通过整理云资源来优化成本并生成相关报告，帮助你理清云基础设施成本。Google Cloud Platform 每月支出不超过 $5,000 时免费。
  * [fivenines.io](https://fivenines.io/) - 带实时仪表板和告警的 Linux 服务器监控 - 最多监控 5 台服务器永久免费，检查间隔为 60 秒。无需信用卡。
  * [FlareWarden](https://flarewarden.com) - 在线状态、内容、依赖项和 SSL 监控，支持多区域验证和状态页。免费方案包含 15 个监控项，每 5 分钟检查一次，历史记录保留 90 天。
  * [Gairė](https://gaire.lt/en) - 网站变更监控，用于研究、价格变动、缺货/有货监控。免费方案最多每小时检查 10 个页面，通过短信、电子邮件、Webhook 发送告警，支持 Slack/Discord/Telegram 集成。无需信用卡。
  * [Grafana Cloud](https://grafana.com/products/cloud/) - Grafana Cloud 是可组合的可观测性平台，将指标和日志与 Grafana 集成。免费提供：3 名用户、十个仪表板、100 条告警、Prometheus 和 Graphite 中的指标存储 (10,000 个时间序列，保留 14 天)、Loki 中的日志存储 (50 GB 日志，保留 14 天)
  * [healthchecks.io](https://healthchecks.io) - 监控你的 cron 任务和后台任务。最多 20 个检查项免费。
  * [hypermonitors.com](https://hypermonitors.com) - 从三个不同地点 (ZH - NYC - SG) 监控你的基础设施，每次故障都会在发送告警前从第 2 个地点复查。5 个监控项、5 分钟检查间隔永久免费。
  * [incidenthub.cloud](https://incidenthub.cloud/) - 云和 SaaS 状态页聚合器 - 20 个监控项和 2 个通知渠道 (Slack 和 Discord) 永久免费。
  * [inspector.dev](https://www.inspector.dev) - 不到一分钟即可获得完整的实时监控仪表板，提供永久免费层级。
  * [instatus.com](https://instatus.com) - 10 秒内获得精美的状态页。永久免费，订阅者和团队数量不限。
  * [isitdownstatus.com](https://isitdownstatus.com) – 免费的公共 JSON API，返回 500+ 个热门服务 (GitHub、Stripe、AWS 等) 的实时状态。无需身份验证，已启用 CORS。
  * [LastPing](https://lastping.dev) - 面向 AI 代理、cron 任务和 CI 的失联触发开关。个人免费，监控项和目标数量不限。让 AI 代理为一切建立监控，包括它们自身。
  * [linkok.com](https://linkok.com) - 在线失效链接检查器，对最多 100 个页面的小型网站免费，对开源项目完全免费。
  * [loader.io](https://loader.io/) - 有使用限制的免费负载测试工具
  * [MarionetteOps.com](https://www.marionetteops.com/) - 服务器监控、公共状态页和服务在线状态监控。
  * [Middleware.io](https://middleware.io/) -  Middleware 可观测性平台提供应用和技术栈的完整可见性，让你大规模监控和诊断问题。面向开发者社区提供永久免费方案，支持最多 1M 条日志事件的日志监控，以及最多 2 台主机的基础设施监控和 APM。
  * [Monitorable](https://monitorable.io) - 适用于 Linux (裸机、VM、LXC) 的服务器健康监控：主机和 Docker 指标、systemd 服务及 SMART 磁盘健康状态，支持告警和 OpenTelemetry Collector 代理。3 台服务器免费，无需信用卡。
  * [MonitorMonk](https://monitormonk.com) - 极简在线状态监控，配有精美状态页。Forever Free 方案为 10 个网站或 API 端点提供 HTTPS、关键词、SSL 和响应时间监控，并提供 2 个仪表板/状态页。
  * [netdata.cloud](https://www.netdata.cloud/) - Netdata 是收集实时指标的开源工具。它是一款持续发展的产品，也可以在 GitHub 上找到！
  * [newrelic.com](https://www.newrelic.com) - New Relic 可观测性平台旨在帮助工程师打造更完善的软件。从单体应用到 Serverless，你可以为所有内容添加检测，然后分析、排查和优化整个软件栈。免费层级每月提供 100GB 免费数据摄取、一名免费全权限用户，以及不限量免费基础用户。
  * [OnlineOrNot.com](https://onlineornot.com/) - OnlineOrNot 为网站和 API 提供在线状态监控，并监控 cron 任务和计划任务。还提供状态页。前五个检查项免费，检查间隔为 3 分钟。免费层级通过 Slack、Discord 和电子邮件发送告警。
  * [OntarioNet.ca CN Test](https://cntest.ontarionet.ca) - 检查网站是否被中国的 Great Firewall 屏蔽。通过比较中国服务器和美国服务器检测到的 DNS 结果及 ASN 信息来识别 DNS 污染。
  * [OpenUptime](https://openuptime.app) - 托管式在线状态监控和状态页。免费层级包含 3 个活跃监控项，检查间隔为 5 分钟，每月 26,000 次检查和 100 封电子邮件，检查历史保留 30 天。
  * [pagecrawl.io](https://pagecrawl.io/) -  监控网站变更，最多 6 个监控项免费，每天检查一次。
  * [pagertree.com](https://pagertree.com/) - 简单易用的告警和值班管理界面。最多 5 名用户免费。
  * [phare.io](https://phare.io/) - 免费的在线状态监控，最多支持 100,000 个事件，项目和状态页数量不限。
  * [pingbreak.com](https://pingbreak.com/) - 现代在线状态监控服务。检查不限量 URL，通过 Discord、Slack 或电子邮件接收宕机通知。
  * [Pingmeter.com](https://pingmeter.com/) - 5 个在线状态监控项，检查间隔为 10 分钟。监控 SSH、HTTP、HTTPS 和任意自定义 TCP 端口。
  * [pingpong.one](https://pingpong.one/) - 带监控功能的高级状态页平台。免费层级包含一个可自定义的公共状态页，配有 SSL 子域名。为开源项目和非营利组织免费提供 Pro 方案。
  * [PingWise](https://pingwise.com/) - 基于 Quorum 的在线状态监控，在 6 个不同大洲使用 15 个探针。按额度计价，每月提供 650,000 次免费检查 (相当于 75 个免费监控项，每 5 分钟检查一次)。无需信用卡，用户数量不限。
  * [Prismix](https://prismix.dev) - 免费 REST API (GET /api/v1/statuses)，返回 75+ 个 AI 服务的实时运行状态，包括 OpenAI、Anthropic、Gemini、Mistral 等。无需身份验证。[提供免费层级，Pro 为 $10/月]
  * [Pulsetic](https://pulsetic.com) - 包含 10 个监控项、6 个月的历史在线状态/日志、不限量状态页和自定义域名！永久免费，电子邮件告警不限量。无需信用卡。
  * [RealUptime](https://realuptime.io) - 每 3 分钟从 4 个区域检查在线状态，提供支持 100 名订阅者的公共状态页，以及 API、CLI、Terraform 和 MCP 访问。免费提供 10 个监控项，允许商业使用，无需信用卡。
  * [Relvato](https://www.relvato.com) - 持续网站监控 - Relvato 在每次代码更新后重新检查网站的所有关键指标 (性能、关键用户流程、视觉设计、安全、SEO、法律合规性、无障碍性等)。一个网站免费，无需信用卡。也提供 MCP。
  * [robusta.dev](https://home.robusta.dev/) - 基于 Prometheus 的强大 Kubernetes 监控。可使用自己的 Prometheus，或安装一体化套件。免费层级最多包含 20 个 Kubernetes 节点。通过 Slack、Microsoft Teams、Discord 等发送告警。支持与 PagerDuty、OpsGenie、VictorOps、DataDog 和许多其他工具集成。
  * [Runframe](https://runframe.io/) - 值班告警、事件管理及公共/私有状态页。免费方案最多包含 5 名用户、1 个团队、1 个值班排班、基础状态页、事件生命周期管理及 Slack 原生事件响应。
  * [SearchVitals](https://searchvitals.com) - 实时 Core Web Vitals (INP/LCP/CLS) 诊断、在线状态监控及爬虫访问测试。免费方案包含 5 个在线状态检查项 (10 分钟间隔) 和免费在线审计工具。
  * [Servervana](https://servervana.com) - 支持大型项目和团队的高级在线状态监控。提供 HTTP 监控、基于浏览器的监控、DNS 监控、域名监控、状态页等。免费层级包含 10 个 HTTP 监控项、1 个 DNS 监控项和一个状态页。
  * [Simple Observability](https://simpleobservability.com) - 在统一的指标和日志平台中提供强大的服务器监控，无需复杂设置。一台服务器免费。
  * [sitesure.net](https://sitesure.net) - 网站和 cron 监控 - 免费提供 2 个监控项
  * [skylight.io](https://www.skylight.io/) - 前 100,000 次请求免费 (仅限 Rails)
  * [statuscake.com](https://www.statuscake.com/) - 网站监控，免费提供不限量测试，但有使用限制
  * [statusgator.com](https://statusgator.com/) - 状态页监控，免费提供 3 个监控项
  * [superlog.sh](https://superlog.sh/) - 开源 OpenTelemetry 可观测性 (追踪、日志和指标)，支持 AI 代理事件调查。免费层级每月包含 1M 个 span、5M 条日志和 10M 个指标数据点，保留 30 天，无需信用卡。完全开源，可自托管。
  * [SweetUptime](https://dicloud.net/sweetuptime-server-uptime-monitoring/) - 服务器监控、在线状态监控、DNS 和域名监控。免费监控 10 台服务器、10 个在线状态目标和 10 个域名。
  * [syagent.com](https://syagent.com/) - 非商业用途的免费服务器监控服务，提供告警和指标。
  * [The Network Tools](https://thenetworktools.com) - 自动化域名和网络基础设施监控：定期执行 DNS 健康、SSL 证书到期和电子邮件安全 (SPF/DKIM/DMARC) 检查，提供公共 API 和 MCP 服务器。免费层级包含 3 个受监控域名、webhook，以及每分钟 100 次请求的 API。
  * [UptimeObserver.com](https://uptimeobserver.com) - 获得 20 个在线状态监控项，检查间隔为 5 分钟，配有可自定义状态页，即使商业用途也可使用。通过电子邮件和 Telegram 接收不限量实时通知。开始使用无需信用卡。
  * [uptimetoolbox.com](https://uptimetoolbox.com/) - 免费监控五个网站，检查间隔为 3 分钟，提供公共状态页。
  * [Wachete](https://www.wachete.com) - 监控五个页面，每 24 小时检查一次。
  * [Watchgoose](https://watchgoose.com) - 为计划任务、备份和后台作业提供 Cron 任务及心跳监控和状态页，提供 MCP 服务器。免费层级：10 个检查项、200 条 ping 日志记录、电子邮件/聊天/webhook 告警，无需信用卡。为符合条件的开源项目提供开源支持计划。
  * [Xitoring.com](https://xitoring.com/) - 在线状态监控：免费 20 个，Linux 和 Windows Server 监控：免费 5 台，状态页：免费 1 个 - 移动应用、多种通知渠道以及更多功能！
  * [UptimeRobot](https://uptimerobot.com/) - 面向业余项目的免费在线状态监控。包含 50 个监控项，检查间隔为 5 分钟，支持 HTTP、ping、端口和关键词监控。
  * [Pingaroo](https://pingaroo.dev/) - 1 个网站、2 个 URL、检查间隔为 15 分钟的在线状态检查、SSL/DNS/域名检查、电子邮件告警，无需信用卡。 

**[⬆️ 返回顶部](#table-of-contents)**

<a id="crash-and-exception-handling"></a>
## 崩溃和异常处理

  * [Axiom](https://axiom.co/) - 最多存储 0.5 TB 日志，保留 30 天。包含与 Vercel 等平台的集成、高级数据查询及电子邮件/Discord 通知器。
  * [Bugsink](https://www.bugsink.com/) - 兼容 Sentry-SDK 的错误追踪。每月最多 5,000 个错误免费，自托管时可不限量使用。
  * [bugsnag.com](https://www.bugsnag.com/) - 初始试用结束后，每月最多 2,000 个错误免费
  * [CatchJS.com](https://catchjs.com/) - 带截图和点击轨迹的 JavaScript 错误追踪。对开源项目免费。
  * [elmah.io](https://elmah.io/) - 面向 Web 开发者的错误日志和在线状态监控。为开源项目免费提供 Small Business 订阅。
  * [Embrace](https://embrace.io/) - 移动应用监控。每年最多 1 百万个用户会话的小型团队免费。
  * [Everframe](https://everframe.dev/) - Everframe 将错误追踪、崩溃收集、AI 分类处理、报告者对话和看板集于一体，适用于移动、Web、TV 和 Roku 应用。免费层级包含每月 1000 个活跃安装，不限量错误和崩溃报告、不限量应用和席位、所有 SDK，以及每月 50 份报告的 AI 分类处理。
  * [exceptionless](https://exceptionless.com) - 实时错误、功能、日志报告等。免费提供每月 3k 个事件/1 名用户。开源，易于自托管以不限量使用。
  * [GlitchTip](https://glitchtip.com/) - 简单、开源的错误追踪。兼容开源 Sentry SDK。每月免费提供 1000 个事件，或自托管以不限量使用
  * [honeybadger.io](https://www.honeybadger.io) - 异常、在线状态和 cron 监控。对小型团队和开源项目免费 (12,000 个错误/月)。
  * [Jam](https://jam.dev) - 一键生成对开发者友好的错误报告。免费方案包含不限量 jam。
  * [measure.sh](https://measure.sh/) - 移动应用监控，提供错误、性能追踪和会话回放。每月免费提供 5 GB 数据。自托管时不限量。
  * [memfault.com](https://memfault.com) - 云端设备可观测性和调试平台。为 [Nordic](https://app.memfault.com/register-nordic)、[NXP](https://app.memfault.com/register-nxp) 和 [Laird](https://app.memfault.com/register-laird) 设备免费提供 100 台设备额度。
  * [RealUptime Errors](https://realuptime.io/errors) - 可与 Sentry SDK 配合使用的错误追踪。每月 10,000 个事件免费，保留 14 天; 超过上限后，事件会被拒绝并计数，绝不会收费。
  * [rollbar.com](https://rollbar.com/) - 异常和错误监控，免费方案包含每月 5,000 个错误，用户数量不限，保留 30 天
  * [Semaphr](https://semaphr.com) - 面向移动应用的免费一体化紧急停用开关。
  * [sentry.io](https://sentry.io/) - Sentry 实时追踪应用异常，提供小型免费方案。免费提供每月 5k 个错误/ 1 名用户，自托管时可不限量使用
  * [Vinktar](https://vinktar.com/) - 将错误追踪和产品分析集于一体，由你的编码代理通过 MCP 配置和查询。每月 1M 个事件和 50k 个错误免费，无需信用卡。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="search"></a>
## 搜索

  * [algolia.com](https://www.algolia.com/) - 托管式搜索解决方案，提供拼写容错、相关性和 UI 库，轻松创建搜索体验。免费的 "Build" 方案包含 1M 份文档和每月 10K 次搜索。还免费提供[开发者文档搜索](https://docsearch.algolia.com/)。
  * [bonsai.io](https://bonsai.io/) - 免费提供 1 GB 内存和 1 GB 存储空间
  * [searchly.com](https://www.searchly.com/) - 免费提供 2 个索引和 20 MB 存储空间

**[⬆️ 返回顶部](#table-of-contents)**

<a id="education-and-career-development"></a>
## 教育和职业发展

  * [BylineCV](https://bylinecv.com/) - 基于表单的简历和求职信生成器，帮助通过 ATS 筛选，并在一处管理所有版本。核心简历制作、导出和存储永久免费，AI 使用有每日限额。
  * [Cisco Networking Academy](https://netacad.com/) - 提供与认证要求相匹配的免费课程，涵盖网络安全、网络和 Python 等主题。
  * [CloudCertPrep](https://cloudcertprep.io) - 免费、开源的 AWS 认证模拟考试，为 CLF-C02 提供 1,050+ 道题目。支持限时模拟考试、领域练习、间隔重复和进度追踪。
  * [CodeTrain](https://codetrain.ai) - AI 编程导师，基于你自己的代码库教学，绝不替你编写代码。免费层级：每月 10 节浏览器内课程，Python/JS 在客户端运行，无需信用卡。
  * [DeepLearning.AI Short Courses](https://www.deeplearning.ai/short-courses/) - 行业领先专家提供的免费短期课程，让你在一小时或更短时间内获得使用最新生成式 AI 工具和技术的实践经验。
  * [DevOpsLesson](https://devopslesson.com/) - 免费 DevOps 教程、速查表、故障排查指南、路线图、面试准备和 DevOps 工具：Dockerfile Linter、K8S YAML 文件生成器、Regex Tester。
  * [DevNet Academy](https://devnet-academy.com/) - 面向 Cisco DevNet Expert / CCIE Automation 认证的免费自主进度培训。涵盖 Python Click 和 Flask-RESTx。
  * [Django-tutorial.dev](https://django-tutorial.dev) - 免费在线指南，帮助将 Django 作为第一个框架来学习，并为用户撰写的文章提供免费 dofollow 反向链接。
  * [edX](https://www.edx.org/) - 提供来自 250 所顶尖机构的 4,000 多门免费在线课程，包括 Harvard 和 MIT，重点涵盖计算机科学、工程和数据科学。
  * [Exercism](https://exercism.org) - 免费、开源的编程教育，涵盖 75 多种编程语言，提供真人指导。由非营利组织运营。
  * [免费专业简历模板和编辑器](https://www.overleaf.com/latex/templates/tagged/cv) - 免费平台，提供大量面向资深专业人士的简历模板，可直接复制、完整编辑并下载，已针对 ATS 优化。
  * [FreeCodeCamp](https://www.freecodecamp.org/) - 开源平台，提供数据分析、信息安全、Web 开发等领域的免费课程和认证。
  * [Full Stack Open](https://fullstackopen.com/en/) - 免费的大学水平现代 Web 开发课程，涵盖 React、Node.js、GraphQL、TypeScript 等。完全在线，自主安排进度。
  * [Interactive CV](https://interactive-cv.com) - AI 驱动的简历生成器，支持实时编辑和 ATS 优化。免费层级包含自动将简历转换为高级模板 (Harvard、Europass)、PDF 导出、带不限量职位发布洞察的求职追踪器，以及带聊天/语音功能的简历分享。
  * [Khan Academy](https://www.khanacademy.org/computing/computer-programming) - 免费在线指南，用于学习基础和高级 HTML/CSS、JavaScript 及 SQL。
  * [LabEx](https://labex.io) - 通过交互式实验和真实项目，培养 Linux、DevOps、网络安全、编程、数据科学等技能。
  * [MIT OpenCourseWare](https://ocw.mit.edu/) - MIT OpenCourseWare 在线发布 2,500 多门 MIT 课程的资料，向全球学习者和教育工作者免费分享知识。Youtube 频道位于 [@mitocw](https://www.youtube.com/@mitocw/featured)
  * [Reactive Resume](https://rxresu.me) - 免费、开源的简历生成器，提供数十种模板。支持导出为 PDF、DOCX，还提供可公开分享的简历链接 (自愿启用)。
  * [Roadmap.sh](https://roadmap.sh) - 免费学习路线图，涵盖从 Blockchain 到 UX 设计等开发的各个方面。
  * [SharpSkill](https://sharpskill.dev/) - 技术面试准备平台的免费层级，包含 20 种技术的速查表、抽认卡、测试和代码审查练习，以及按技术和国家划分的公开就业市场数据。
  * [TCM Academy Free Tier](https://tcm-sec.com/academy/tcm-academy-free-tier/) - 免费提供完整的六门课程，为 IT 初学者提供超过 40 小时的培训。
  * [The Odin Project](https://www.theodinproject.com/) - 免费、开源的平台，课程专注于使用 JavaScript 和 Ruby 进行 Web 开发。
  * [W3Schools](https://www.w3schools.com/) - 提供 HTML、CSS、JavaScript 等 Web 开发技术的免费教程。
  * [WebTerm Learn](https://learn.webterm.app) - 在浏览器中的模拟终端内学习 Linux 终端、Git 和 Vim。全部 129 节课均免费; 每门课程的第一节课无需账户。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="email"></a>
## 电子邮件

  * [Unitpost](https://www.unitpost.com/) - AI 优先的事务性和营销电子邮件服务。免费层级：5,000 封电子邮件/月、200 封电子邮件/天、10,000 个联系人、5 个域名。无需信用卡。提供 SDK、MCP 和 REST API。
  * [10minutemail](https://10minutemail.com) - 用于测试的免费临时电子邮件。
  * [AhaSend](https://ahasend.com) - 事务性电子邮件服务，每月 1000 封电子邮件免费，免费方案提供不限量域名、团队成员、webhook 和消息路由。
  * [AliasMail](https://aliasmail.space/) - 保护隐私的电子邮件转发和别名服务，提供 HMAC-SHA256 签名 webhook 及自定义别名标识。免费层级包含永久电子邮件转发、自定义别名及 webhook 集成，无需信用卡。
  * [addy.io](https://addy.io) - 开源匿名电子邮件转发，免费创建不限量电子邮件别名
  * [anon.li Alias](https://anon.li/alias) - 开源匿名电子邮件别名/转发解决方案，支持 PGP 加密和回复功能，免费方案提供 10 个随机别名和 1 个自定义别名，以及开发者 API 和 CLI。
  * [Antideo](https://www.antideo.com) - 免费层级每小时提供 10 次 API 请求，用于电子邮件验证、IP 和电话号码验证。无需信用卡。
  * [Anypost](https://anypost.com) - 事务性和群发电子邮件 API。每月免费 3,000 封电子邮件，之后每 1k 封低至 8¢
  * [Atomic Mail](https://atomicmail.ai) - 专为 AI 代理打造的电子邮件，完全免费。支持以编程方式创建收件箱、自定义域名，以及通过开放 JMAP 标准 (RFC 8620/8621) 完整收发邮件; 提供托管式 MCP 服务器。是真正的邮箱服务，而非一次性/临时电子邮件。
  * [Brevo](https://www.brevo.com/) - 每月 9,000 封电子邮件、每天 300 封电子邮件免费
  * [Alias Email](https://alias.email) - 免费提供 10 个 Bump 电子邮件地址、一个自定义域名
  * [Burnermail](https://burnermail.io/) - 免费提供 5 个 Burner 电子邮件地址、1 个邮箱、7 天邮箱历史记录
  * [Buttondown](https://buttondown.com/) - 电子通讯服务。最多 100 名订阅者免费
  * [Canny Pigeons](https://cannypigeons.com/) - DMARC 监控平台，提供 DNS 漂移告警、IP 威胁情报和不限量用户。首个域名免费 - 无需信用卡。
  * [Conduit](https://conduit.email/) - 将收到的电子邮件转换为 webhook，从邮件触发你的 API。该服务完全免费。
  * [Contact.do](https://contact.do/) - 将联系表单放入一个链接中 (联系表单领域的 bitly)
  * [debugmail.io](https://debugmail.io/) - 面向开发者的易用测试邮件服务器
  * [disban.io](https://disban.io/) - 阻止用户使用一次性电子邮件注册，或仅检查电子邮件是否来自一次性服务。每月免费提供 2000 次检查额度，无需信用卡。
  * [dkimvalidator.com](https://dkimvalidator.com/) - 测试电子邮件的 DNS/SPF/DKIM/DMARC 设置是否正确，由 roundsphere.com 提供的免费服务
  * [DMARCmetric](https://dmarcmetric.com/) - DMARC 报告监控，提供具名发件来源、SPF/DKIM 对齐和通俗英语摘要。免费支持 1 个域名：10,000 封邮件/月、30 天历史记录、电子邮件告警，无需信用卡。
  * [DNSExit](https://dnsexit.com/) - 免费提供你的域名下最多 2 个电子邮件地址，附带 100MB 存储空间。支持 IMAP、POP3、SMTP、SPF/DKIM。
  * [DomainCanary](https://domaincanary.com) - DMARC 强制执行服务，保护你的域名免受电子邮件伪造。首个域名免费，提供 90 天报告详情和由你自行发布的分步策略。
  * [eForward](https://eforward.com) - 自定义域名的电子邮件转发。免费方案包含 1 个域名、1 个邮箱、10 个别名 (catch-all 别名也计入)、catch-all，以及使用别名回复/发送邮件 (每天最多 5 名新收件人)。无需信用卡。
  * [Email Spam Tester](https://email-spam-tester.com/) - 测试电子邮件的技术配置、内容、链接权威性和综合评分。还测试邮件将进入何处：收件箱、垃圾邮件或促销。支持 Gmail、GMX、Yahoo、AOL 和其他电子邮件提供商的收件箱测试。免费使用，无需信用卡或注册。也可通过 API 和 MCP 使用。
  * [EmailGuard](https://emailguard.lazrek.com/) - 通过简单的 API 阻止一次性电子邮件、发现拼写错误并验证 MX 记录。每月免费 100 次请求。
  * [EmailJS](https://www.emailjs.com/) - 这不是完整的电子邮件服务器; 而是一个电子邮件客户端，让你无需暴露凭据即可直接从客户端发送邮件，免费层级包含每月 200 次请求、2 个电子邮件模板、最大 50Kb 的请求和有限的联系人历史记录。
  * [EmailLabs.io](https://emaillabs.io/en) - 每月最多免费发送 9,000 封电子邮件，每天最多 300 封。
  * [EmailQo Email Infrastructure Grader](https://emailqo.com/email-grader) - 免费电子邮件基础设施评分工具，检查 SPF、DKIM、DMARC 和邮件服务器配置。对任意域名按 100 分制评分。无需注册。
  * [EmailOctopus](https://emailoctopus.com) - 最多 2,500 名订阅者和每月 10,000 封电子邮件免费
  * [Emailvalidation.io](https://emailvalidation.io) - 每月免费验证 100 个电子邮件地址
  * [Emitlo](https://emitlo.com) - 每月免费 12,000 封电子邮件，提供 Email API 和 SMTP，支持 SPF/DKIM/DMARC，无需信用卡。
  * [EtherealMail](https://ethereal.email) - Ethereal 是模拟 SMTP 服务，主要面向 Nodemailer 和 EmailEngine 用户 (但不限于此)。这是完全免费的非投递型电子邮件服务，邮件绝不会实际投递。
  * [forwardemail.net](https://forwardemail.net) - 自定义域名的免费电子邮件转发。使用你的域名创建并转发不限量电子邮件地址 (**注意**：由于垃圾邮件问题，使用 .casa、.cf、.click、.email、.fit、.ga、.gdn、.gq、.lat、.loan、.london、.men、.ml、.pl、.rest、.ru、.tk、.top、.work 顶级域名时必须付费)
  * [FrostyVerify](https://frostyverify.com) - 电子邮件验证，可通过 Web 应用、REST API 和 MCP 服务器使用 + 每月免费验证 1,000 个电子邮件地址，无需信用卡
  * [Groundmail](https://groundmail.dev) - 事务性电子邮件 API 和 SMTP 中继。每月免费 3,000 封电子邮件 (100 封/天)，支持三个域名、三个代理邮箱，包含入站邮件。 
  * [Imitate Email](https://imitate.email) - 沙箱电子邮件服务器，用于在 build/qa 和 ci/cd 流程中测试电子邮件功能。免费账户永久免费获得每天 15 封电子邮件。
  * [ImprovMX](https://improvmx.com) - 免费电子邮件转发。
  * [Inboxes App](https://inboxesapp.com) - 每天最多创建 3 个临时电子邮件地址，使用完毕后可通过便捷的 Chrome 扩展删除。非常适合测试注册流程。
  * [inboxkitten.com](https://inboxkitten.com/) - 免费的临时/一次性电子邮件收件箱，邮件最长 3 天后自动删除。开源，可自托管。
  * [Is It Disposable](https://isitdisposable.com/) - 检测并阻止一次性电子邮件地址。免费方案每月提供 250 次查询，无需信用卡。
  * [KaiMail](https://kaimail.net) - 为自定义域名提供带 ARC/DKIM 签名的电子邮件转发。免费方案包含 1 个域名、1 个邮箱、300 封电子邮件/月，以及最大 1MB 的邮件大小。也提供电子邮件接收 webhook。为开源项目提供特别方案。
  * [mail-tester.com](https://www.mail-tester.com) - 测试电子邮件的 DNS/SPF/DKIM/DMARC 设置是否正确，每月免费 20 次。
  * [Mailpassed DMARC monitoring](https://mailpassed.com/monitor) - 使用通俗英语解释 DMARC 报告的仪表板。一个域名永久免费，提供 30 天视图和 13 个月的报告历史记录，无需信用卡
  * [Maileroo](https://maileroo.com) - 面向开发者的 SMTP 中继和电子邮件 API。每月 5,000 封电子邮件，域名数量不限，提供免费电子邮件验证、黑名单监控、邮件测试器等。
  * [mailcatcher.me](https://mailcatcher.me/) - 捕获邮件，并通过 Web 界面展示。
  * [mailchannels.com](https://www.mailchannels.com) - 电子邮件 API，支持 REST API 和 SMTP 集成，每月最多 3,000 封电子邮件免费。
  * [UserCheck](https://www.usercheck.com) - 防止用户使用临时电子邮件地址注册，每小时 120 次请求 (每月约 86,400 次)
  * [Maildroppa](https://maildroppa.com) - 最多 100 名订阅者、不限量电子邮件及自动化功能免费。
  * [MailerLite.com](https://www.mailerlite.com) - 每月 1,000 名订阅者、每月 12,000 封电子邮件免费
  * [MailerSend.com](https://www.mailersend.com) - Email API、SMTP，每月免费 500 封事务性电子邮件，每天 100 次 API 请求
  * [mailinator.com](https://www.mailinator.com/) - 免费的公共电子邮件系统，可以使用任意收件箱
  * [Mailjet](https://www.mailjet.com/) - 每月免费 6,000 封电子邮件 (每天发送上限为 200 封电子邮件)
  * [Mailkube](https://mailkube.com/) - 面向开发者的电子邮件基础设施，每月免费 4,000 封电子邮件，包含不限量域名
  * [mailsac.com](https://mailsac.com) - 用于临时电子邮件测试的免费 API、免费公共电子邮件托管、出站邮件捕获、邮件转 slack/websocket/webhook (每月 API 上限为 1,500 次)
  * [Mailtrap.io](https://mailtrap.io/) - Email API 和 SMTP，每月免费 4,000 封电子邮件，每天上限为 150 封。Email Marketing 包含 500 个联系人和每月 1,500 封电子邮件。Email Sandbox 包含每月 50 封测试电子邮件、一个沙箱和最多 10 封已存储邮件。
  * [Mutant Mail](https://www.mutantmail.com/) - 免费提供 10 个电子邮件 ID、1 个域名、1 个邮箱。所有电子邮件 ID 共用单个邮箱。
  * [mxRaven](https://mxraven.com/) - 可编程入站电子邮件基础设施，支持 webhook、转发和自动回复路由，还提供持久的拉取式事件流，无需公共端点即可消费邮件。免费层级包含每月 1,000 个出站任务和 1,000 个入站任务、1 个工作区和 1 个域名。
  * [OneSignal](https://onesignal.com/) - 每月 10,000 封电子邮件，无需信用卡。
  * [Orbisearch](https://orbisearch.com) - 免费批量电子邮件验证工具，每天验证 100 次，无需注册。
  * [Parsio.io](https://parsio.io) - 免费电子邮件解析器 (转发电子邮件、提取数据、发送到你的服务器)
  * [Pharos](https://pharos.email) - 面向开发者的事务性电子邮件 API 和 SMTP 中继服务。每月免费 3,000 封电子邮件。
  * [Plunk](https://useplunk.com) - 每月免费 3K 封电子邮件
  * [Postmark](https://postmarkapp.com/) - 每月免费 100 封电子邮件，DMARC 每周摘要不限量。
  * [Proton Mail](https://proton.me/mail) -  免费安全电子邮件账户服务提供商，内置端到端加密。免费提供 1GB 存储空间。
  * [Reloop](https://reloop.sh) - 面向开发者的事务性电子邮件 API 和 SMTP。免费方案：3,000 封电子邮件/月、200 封电子邮件/天、一个自定义域名和一个代理收件箱。
  * [Resend](https://resend.com) - 面向开发者的事务性电子邮件 API。每月 3,000 封电子邮件、每天 100 封电子邮件免费，支持三个自定义域名。
  * [SendBridge Mail Tester](https://sendbridge.com/mail-tester) — 免费电子邮件送达率测试，无需注册。生成唯一收件箱地址，然后分析 SPF、DKIM、DMARC、Rspamd 垃圾邮件评分、23+ 个 RBL 黑名单、反向 DNS 和内容质量。测试次数不限，数秒内出结果，报告页面可分享。
  * [Sender](https://www.sender.net) - 每月最多 15,000 封电子邮件，最多 2,500 名订阅者
  * [Sendpulse](https://sendpulse.com) - 每月 500 名订阅者、每月 15,000 封电子邮件免费
  * [SendRaven](https://sendraven.ai) - SendRaven 提供用于事务性电子邮件和代理驱动对话的电子邮件 API，包含入站回复和会话线程。免费层级包含每月 3,000 封出站电子邮件、不限量联系人和入站回复，需要信用卡。
  * [SendStreak](https://www.sendstreak.com/) - 电子邮件框架即服务，为你自己的 SMTP 服务器 (例如 AWS、Maileroo、Gmail) 添加模板、自动化、历史记录等功能。每天最多 100 封电子邮件免费，无时间限制。
  * [SimpleLogin](https://simplelogin.io/) - 开源、可自托管的电子邮件别名/转发解决方案。免费提供 10 个别名，带宽不限，回复/发送不限量。对教育相关人员 (学生、研究人员等) 免费。
  * [SMTPfast](https://smtpfa.st/) - SMTPfast 是面向开发者的简单电子邮件 API，免费层级包含每月 3,000 封电子邮件、1 个域名和 1,000 个联系人，无需信用卡。
  * [Substack](https://substack.com) - 不限量的免费电子通讯服务。当你对其收费时才需付费。
  * [Suped](https://www.suped.com/) - 易于使用的 DMARC 监控平台。免费方案涵盖一个域名，每月最多 1,000 封电子邮件。
  * [Sweego](https://www.sweego.io/) - 面向开发者的欧洲事务性电子邮件 API。每天免费 100 封电子邮件。
  * [temp-mail.io](https://temp-mail.io) - 免费的一次性临时电子邮件服务，可同时使用多个邮箱并支持转发
  * [Temp-Mail.org](https://temp-mail.org/en/) - 使用多种域名的临时/一次性邮件生成器。每次重新加载页面，电子邮件地址都会刷新。完全免费，其服务不含任何收费项。
  * [TempMailDetector.com](https://tempmaildetector.com/) - 每月最多免费验证 200 封电子邮件，并判断邮件是否为临时邮件。
  * [turboSMTP](https://serversmtp.com) - SMTP 中继服务，每天 200 封电子邮件或每月 6000 封电子邮件免费，永久免费，无时间限制，不过期。提供 Web API、SPF/DKIM 身份验证、退订管理、1 个发件域名、2 个 API 密钥、2FA、工单和聊天支持，符合 GDPR。
  * [Tuta](https://tuta.com/) - 免费安全电子邮件账户服务提供商，内置端到端加密，无广告、无追踪。免费提供 1GB 存储空间、一个日历 (Tuta 也提供[付费方案](https://tuta.com/pricing)。)。Tuta 还部分[开源](https://github.com/tutao/tutanota)，因此你可以自托管。
  * [VaelMail](https://vaelmail.com) - 隐私优先的 Webmail，采用确定性的 16 位账户密钥，且无需任何电话验证。免费层级包含 50 MB 仅接收邮箱存储、不限量子地址，以及持久的 @vael.pw 别名，无需信用卡。
  * [Verifalia](https://verifalia.com/email-verification-api) - 实时电子邮件验证 API，提供邮箱确认和一次性电子邮件地址检测; 每天免费验证 25 个电子邮件地址。
  * [verimail.io](https://verimail.io/) - 批量及 API 电子邮件验证服务。每月免费验证 100 次
  * [Waitlio](https://waitlio.com/) - 面向产品发布的候补名单管理软件。创建品牌化候补名单页面、收集和验证电子邮件订阅者、使用标签和分析功能管理注册。免费方案包含每月 100 名订阅者、1 个候补名单和 API 访问。
  * [Wraps](https://wraps.dev) - 部署到你自己的 AWS 账户 (SES) 的电子邮件基础设施，配有仪表板。直接向 AWS 支付发送费用。免费方案涵盖 1 个 AWS 账户，域名和联系人数量不限。
  * [ZeroSMTP](https://github.com/msgwing/ZeroSMTP) - 在 msgwing.com 域名上的免费 SMTP 中继，每天最多 200 封电子邮件，无付费层级。仅从共享的 @msgwing.com 地址发送 (无自定义域名)。提供 15 种语言的开箱即用代码示例，以及 Windows Server/Linux/网络打印机设置指南。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="feature-toggles-management-platforms"></a>
## 功能开关管理平台

  * [Abby](https://www.tryabby.com) - 开源功能开关和 A/B 测试。配置即代码，完全类型化的 Typescript SDK。与 Next.js 和 React 等框架紧密集成。慷慨的免费层级和低价的扩容选项。
  * [ConfigCat](https://configcat.com) - ConfigCat 是以开发者为中心的功能开关服务，团队规模不限、支持出色，价格合理。免费方案最多包含 10 个开关、两个环境、1 个产品，每月 5 百万次请求。
  * [Featureflip](https://featureflip.io/) - Featureflip 是全功能的功能开关平台，通过自动提交自己的 pull request 来移除自身已失效的开关。免费方案包含 10 个开关、2 个环境、1 个项目、3 名用户，且无使用量上限。
  * [Flagpool](https://www.flagpool.io/en/) - 专注于简单易用的功能开关管理平台。免费方案包含每月最多创建 10 个新开关，请求和定向规则不限量。
  * [Flagsmith](https://flagsmith.com) - 充满信心地发布功能; 在 Web、移动端和服务端应用中管理功能开关。可使用其托管 API、部署到你自己的私有云或本地运行。
  * [GrowthBook](https://growthbook.io) - 开源功能开关和 A/B 测试提供商，内置贝叶斯统计分析引擎。最多 3 名用户免费，功能开关和实验数量不限。
  * [Rollgate](https://rollgate.io) - 托管在欧盟的功能开关管理，支持定时发布、即时回滚和 A/B 测试。包含 12 个 SDK。免费方案每月最多 500K 次 API 请求、开关不限量、3 名团队成员，无需信用卡。
  * [Statsig](https://www.statsig.com) - 功能管理、A/B 测试、分析等的强大平台。其慷慨的免费方案提供不限量席位、开关、实验和动态配置，支持每月最多 1 百万个事件。


**[⬆️ 返回顶部](#table-of-contents)**

<a id="font"></a>
## 字体

  * [Befonts](https://befonts.com/) - 提供多款可用于个人或商业用途的独特字体。
  * [Bunny](https://fonts.bunny.net) - 注重隐私的 Google Fonts
  * [dafont](https://www.dafont.com/) - 本网站上展示的字体归其作者所有，或为免费软件、共享软件、演示版本，或属于公共领域。
  * [Everything Fonts](https://everythingfonts.com/) - 提供多种工具; @font-face、单位转换器、字体 Hinting 工具和字体提交工具。
  * [Font Squirrel](https://www.fontsquirrel.com/) - 获商业使用许可的免费软件字体。手工精选这些字体，并以易于使用的格式呈现。
  * [FontGet](https://www.fontget.com/) - 提供多种可供下载的字体，并按标签整齐分类。
  * [fonts.xz.style](https://fonts.xz.style/) - 使用 CSS 向网站提供字体族的免费开源服务。
  * [Fontsensei](https://fontsensei.com/) - 由用户打标签的开源 Google 字体。支持 CJK (中文、日文、韩文) 字体标签。
  * [Fontshare](https://www.fontshare.com/) - 是一项免费字体服务。它是不断增长的专业级字体集合，个人和商业使用 100% 免费。
  * [Google Fonts](https://fonts.google.com/) - 许多免费字体可通过下载或链接到 Google 的 CDN 轻松快速地在网站上安装。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="forms"></a>
## 表单

  * [Backforms](https://backforms.com) - 多渠道无头表单后端，免费方案每月提供 300 次提交、垃圾邮件防护，并通过 WhatsApp (BYOK)、Telegram、Discord 和电子邮件提供即时告警。
  * [BootForm](https://bootform.com/) - 面向构建者的表单后端。免费方案：每月 250 次提交，表单数量不限。提供电子邮件和 Discord 通知、蜜罐/CAPTCHA，以及 MCP 服务器，让 AI 编码代理可以创建和配置表单并管理提交。
  * [FabForm](https://fabform.io/) - 面向智能开发者的表单后端平台。免费方案允许每月 250 次表单提交。友好的现代 GUI。可与 Google Sheets、Airtable、Slack、Email 等集成。
  * [Feathery](https://feathery.io) - 强大且对开发者友好的表单生成器。可构建注册和登录、用户引导、支付流程、复杂金融应用等。免费方案允许每月最多 250 次提交和五个活跃表单。
  * [feedback.fish](https://feedback.fish/) - 免费方案允许收集总计 25 次反馈提交。提供 React 和 Vue 组件，易于集成。
  * [FluidForms](https://fluidforms.ai/) - 带 AI 驱动逻辑的表单生成器和后端。免费方案包含每月 100 份回复、表单数量不限 (包括 AI 创建的表单)、webhook 和嵌入功能。
  * [Form.taxi](https://form.taxi/) - 用于 HTML 表单提交的端点。提供通知、垃圾邮件拦截和符合 GDPR 的数据处理。基础使用免费方案。
  * [Formboost.app](https://formboost.app) - 面向开发者的表单后端，提供简单的 HTTP 端点，每月免费 500 次提交，含垃圾邮件防护、电子邮件通知，以及内置的 Slack、Discord 和 Telegram 集成。无需后端。
  * [Formcarry.com](https://formcarry.com) - HTTP POST 表单端点，免费方案允许每月 100 次提交。
  * [Formester.com](https://formester.com) - 在你的网站上分享和嵌入独特外观的表单，对创建的表单数量没有限制，功能也不因方案而受限。每月最多免费获得 100 次提交。
  * [Formgong](https://formgong.com/) - 面向需要联系或其他表单的生成式网站的多语言表单后端。免费层级：250 次提交/月、电子邮件和 Telegram 通知。
  * [Forminit](https://forminit.com/) - 面向开发者的无头表单后端。免费方案允许每月 100 次表单提交，包含文件上传、服务端字段验证、电子邮件通知、垃圾邮件防护和 Zapier。
  * [FormKeep.com](https://www.formkeep.com/) - 表单数量不限，每月 50 次提交，含垃圾邮件防护、电子邮件通知，以及可导出 HTML 的拖放式设计器。其他功能包括自定义字段规则、团队，以及与 Google Sheets、Slack、ActiveCampaign 和 Zapier 的集成。
  * [Form Plume](https://formplume.com) - Form Plume 是面向 HTML 和 JavaScript 表单的表单后端。一个端点即可获得垃圾邮件过滤、电子邮件通知、文件上传、webhook 和一个整洁的收件箱。每月 500 次提交免费。
  * [Formlane](https://smallwerk.com/formlane) - Formlane 是面向静态网站、网站构建器或 AI 构建应用的表单后端。一个端点即可获得带 reply-to 的电子邮件通知、无需 captcha 的垃圾邮件过滤以及 CSV 导出。所有提交内容都存储在法兰克福。免费方案：250 次提交/月，无试用期。
  * [formlets.com](https://formlets.com/) - 在线表单，每月不限量单页表单，每月 100 次提交，含电子邮件通知。
  * [forms.app](https://forms.app/) - 创建具有条件逻辑、自动评分计算器和 AI 等强大功能的在线表单。使用免费方案最多收集 100 份回复，将表单嵌入网站，或通过链接使用。
  * [formspark.io](https://formspark.io/) -  表单转电子邮件服务，免费方案允许表单数量不限，每月 250 次提交，由客户协助团队提供支持。
  * [Formspree.io](https://formspree.io/) - 使用 HTTP POST 请求发送电子邮件。免费层级限制每个表单每月 50 次提交。
  * [Formsubmit.co](https://formsubmit.co/) - 为你的 HTML 表单提供简单的表单端点。永久免费。无需注册。
  * [FormTango](https://formtango.com) - 面向静态网站和 AI 构建应用的表单后端。免费方案：每月 100 次提交、表单数量不限、垃圾邮件过滤和电子邮件通知。无需账户即可通过 API 创建端点。
  * [Formware.io](https://formware.io/) - 无需懂编程，即可在几秒内创建完全响应式且引人入胜的表单，并免费收集不限量回复！
  * [HeroTofu.com](https://herotofu.com/) - 带机器人检测和加密存档的表单后端。通过 UI 将提交内容转发到电子邮件、Slack 或 Zapier。可使用你自己的前端。无需服务器端代码。免费方案提供不限量表单和每月 100 次提交。
  * [HeyForm.net](https://heyform.net/) - 拖放式在线表单生成器。免费层级允许创建不限量表单并收集不限量提交。附带预置模板、反垃圾邮件功能和 100MB 文件存储空间。
  * [Jotform.com](https://jotform.com/) - 免费创建在线表单、收集提交、接受付款、自动化工作流程，并通过内置电子签名获取文档签署。免费方案包含 5 个表单、每月 100 次提交、10 份电子签名文档、10 次付款提交等。
  * [Kwes.io](https://kwesforms.com/) - 功能丰富的表单端点。与静态网站配合良好。免费方案包含最多 1 个网站和每月最多 50 次提交。
  * [Lucid Forms](https://lucidforms.co/) - 面向网站的表单端点。无需构建后端，即可为任意 HTML、JS 框架或无代码网站添加可用的联系表单。免费方案包含每月 250 次提交、电子邮件通知、智能垃圾邮件过滤和 Google Sheets 集成。
  * [Makeform](https://www.makeform.ai/) - 基于聊天的表单生成器。免费表单生成器，表单和提交数量不限。99% 的功能免费，包括添加徽标、条件逻辑、文件上传、付款、集成和 webhook。Pro 方案 ($19/月) 可移除 Makeform 品牌标识、使用自定义域名和团队功能。Business 方案 ($59/月) 支持 RBAC、电子邮件验证和单点登录 (SSO)。
  * [Nisuform](https://nisuform.com) - 简单、易用且安全的表单后端，适用于任何网站，配有精美的表单模板和直观的表单生成器。支持 AI，提供 MCP。免费方案包含 100 次免费提交、垃圾邮件防护和 turnstile。
  * [Pageclip](https://pageclip.co/) - 免费方案允许一个站点、一个表单和每月 1,000 次提交。
  * [SimplePDF.eu](https://simplepdf.eu/embed) - 在你的网站上嵌入 PDF 编辑器，将任意 PDF 转换为可填写表单。免费方案允许不限量 PDF，每个 PDF 提供三次提交。
  * [smartforms.dev](https://smartforms.dev/) - 面向你网站的强大且易用的表单后端，永久免费方案提供每月 50 次提交、250MB 文件存储、Zapier 集成、CSV/JSON 导出、自定义重定向、自定义响应页面、Telegram 和 Slack 机器人、单封电子邮件通知。
  * [staticforms.dev](https://www.staticforms.dev/) - 无需任何服务端代码即可免费集成 HTML 表单。用户提交表单后，包含表单内容的电子邮件将发送到你注册的地址。
  * [Survicate](https://survicate.com/) - 用一个工具从所有来源收集反馈，并发送后续调查。自动分析反馈，用 AI 提取洞察。免费提供电子邮件、网站、应用内或移动端调查、AI 调查创建器，以及每月 25 份回复。
  * [Tally.so](https://tally.so/) - 99% 的功能均免费。免费层级让你拥有：不限量表单、不限量提交、电子邮件通知、表单逻辑、收款、文件上传、自定义感谢页面以及更多功能。
  * [Typeform.com](https://www.typeform.com/) - 在网站上加入设计精美的表单。免费方案仅允许每个表单十个字段和每月 100 份回复。
  * [Vidhook](https://vidhook.io/) - 通过回复率高的精美调查收集反馈。免费方案包含 1 个活跃调查、每份调查 25 份回复和可自定义模板。
  * [WaiverCat](https://waivercat.com) - 带 REST API 的电子签名平台。你可以通过 webhook 接收通知。免费方案会为已签署文档添加水印，但允许不限量信封和签名。
  * [Web3Forms](https://web3forms.com) - 面向静态网站和 JAMStack 网站的联系表单，无需编写后端代码。免费方案允许不限量表单、不限量域名和每月 250 次提交。
  * [whatayarn](https://whatayarn.com/) - 在线表单生成器。免费版提供不限量表单和回复，遵循合理使用原则。
  * [Wufoo](https://www.wufoo.com/) - 可在网站上使用的快速表单。免费方案每月提交上限为 100 次。
  * [FormNX](https://FormNX.com/) - 免费创建不限量表单，获得不限量提交。使用专业制作的 1000+ 表单模板，或从头创建表单。可获得电子邮件通知、表单逻辑、收款、文件上传、自定义感谢页面等众多功能。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="generative-ai"></a>
## 生成式 AI

  * [Arize AX](https://arize.com/) - AI 可观测性和评估平台，帮助团队理解、评估并持续改进 AI 代理和应用。免费方案包含不限量用户和评估、每月 25k 个 span 和 1GB 摄取、保留 15 天，以及 Signal (每月 10 个问题)。无需信用卡。提供基于 Arize Phoenix 的自托管开源选项。
  * [Braintrust](https://www.braintrustdata.com/) - 面向生成式 AI 的评估、提示词演练场和数据管理。免费方案每周最多提供 1,000 行私有评估数据。
  * [Clair](https://askclair.ai/) - 临床 AI 参考工具。学生可免费使用专业工具套件，包含开放搜索、临床摘要、医学审查、药物相互作用、ICD-10 编码和 Stewardship。此外，专业套件还提供免费试用。
  * [Comet Opik](https://www.comet.com/site/products/opik/) - 在你的开发和生产全生命周期中评估、测试和交付 LLM 应用。[#opensource](https://github.com/comet-ml/opik/)
  * [evalship](https://evalship.com) - 测试、监控并优化产品发出的每一次 AI 调用，并在失败时通知你。免费支持 1 个私有仓库、2 名用户、每月 5,000 个事件和 30 天历史记录。对公共仓库免费。
  * [Future AGI](https://futureagi.com) - 开源平台，用于评估、观测和改进 LLM 与 AI 代理应用，支持追踪、评估、模拟和护栏。免费层级包含 50GB 存储、2K 评估额度、每月 100K 次 AI 网关请求、1M tokens 文本代理模拟及 60 分钟语音模拟，并提供不限量项目/席位和 $0 平台成本的 BYOK LLM-as-judge。[#opensource](https://github.com/future-agi/future-agi)
  * [Gonka Broker](https://gonkabroker.com/) - 面向开源模型的 OpenAI 兼容 API，由去中心化的 Gonka.ai GPU 网络提供服务。每月免费 1M+ tokens。可与众多 AI 工具轻松集成。
  * [Langfuse](https://langfuse.com/) - 开源 LLM 工程平台，帮助团队协作调试、分析和迭代其 LLM 应用。永久免费方案包含每月 50k 次观测和全部平台功能。[#opensource](https://github.com/langfuse/langfuse)
  * [LangWatch](https://langwatch.ai) - 一个 LLMOps 平台，帮助 AI 团队衡量、监控并优化 LLM 应用的可靠性、成本效益和性能。借助强大的 DSPy 组件，我们让工程师与非技术团队无缝协作，对生成式 AI 产品进行微调并投入生产。免费方案包含全部平台功能、每月 1k 条追踪和 1 个工作流 DSPy 优化器。[#opensource](https://github.com/langwatch/langwatch)
  * [Latitude](https://latitude.so) - 开源 (MIT) LLM 可观测性和评估平台，用于追踪、监控并评估生产环境中的 AI 代理。免费 Starter 方案包含每月 20K 额度、30 天数据保留和不限量席位。[#opensource](https://github.com/latitude-dev/latitude-llm)
  * [Lumenfall.ai](https://lumenfall.ai/) - AI 媒体网关，通过 OpenAI 兼容 API 提供对领先图像生成模型的统一访问。平台本身免费使用，无加价，也无订阅费。大多数模型的推理成本按提供商价格计费，但 FLUX.1 [schnell] FP8 为注册用户永久免费提供，使用量不限。内置故障转移和提供商韧性保障。
  * [Maxim](https://www.getmaxim.ai) - LLM 评估和可观测性平台，提供代理模拟和提示词演练场。免费层级提供每月 10k 条日志，并可访问提示词演练场、模拟和通过 BYOK 进行的评估。
  * [Mediaworkbench.ai](https://mediaworkbench.ai) - MediaWorkbench.ai 为 Azure OpenAI、DeepSeek 和 Google Gemini 模型提供 100,000 个免费单词额度，让用户能够使用强大的代码生成、深度研究和图像生成工具。
  * [onomeo](https://onomeo.com/) - Onomeo 为你提供一把钥匙，可访问数十个 AI 模型。使用标准 OpenAI 格式，直接插入 Cline、SillyTavern 或 Open WebUI 等工具。35 个模型完全免费 (每位用户 60 次请求 / 5 小时，所有用户共享 450 次 / 5 小时)。每日签到额度让你可以使用 Claude 和 GPT 等大模型，但有每日上限。额外额度起价为 $5/月。我们正处于公开测试阶段，因此可能偶尔不稳定。它非常适合休闲使用，但尚未准备好作为日常主力工具。随时欢迎反馈。
  * [OpenRouter](https://openrouter.ai/models?q=free) - 提供多种免费 AI 模型，包括 DeepSeek R1、V3、Llama 和 Moonshot AI。这些模型在自然语言处理方面表现出色，适用于多样化的开发需求。请注意，虽然这些模型可免费使用，但受速率限制约束。此外，OpenRouter 还为更高级的需求提供付费模型，例如 Claude、OpenAI、Grok、Gemini 和 Nova。
  * [Pollinations.AI](https://pollinations.ai/) - 易于使用的免费图像生成 AI，并提供免费 API。无需注册或 API 密钥，并提供多种集成到网站或工作流中的选项。[#opensource](https://github.com/pollinations/pollinations)
  * [Portkey](https://portkey.ai/) - 面向生成式 AI 应用的控制面板，包含可观测性套件和 AI 网关。每月免费发送和记录最多 10,000 个请求。
  * [ReportGPT](https://ReportGPT.app) - AI 驱动的写作助手。只要你使用自己的 API 密钥，整个平台都是免费的。
  * [Respan](https://www.respan.ai/) - 面向 200+ 个模型、采用统一格式的 LLM 可观测性和网关。免费方案包含每月 100,000 条日志、1,000 个评分、五个数据集、两个评估器和十个提示词，无需信用卡。
  * [telemetry.dev](https://telemetry.dev) - 基于 OpenTelemetry 构建的 AI/LLM 应用可观测性。追踪模型调用和工具步骤的 tokens、成本、延迟和错误; 可通过 HTTP 从任意语言发送 OTLP，或使用 TypeScript SDK。免费方案包含每月 10,000 个 span、保留 7 天、1 个项目和 2 个席位，无需信用卡。
  * [Transcript LOL](https://transcript.lol/) - 使用 AI 将音频或视频转换为文字。利用 LLM 生成摘要和其他洞察。免费层级每天提供 2 次转写。你可以上传文件、录制语音备忘录，或使用 YouTube、Instagram 等平台的链接。免费版还支持 WhatsApp、Telegram，以及直接从云存储导入文件 - Google Drive、Dropbox、Box 和 OneDrive。无需 API 密钥。注册即可使用。还提供适用于手机、桌面和 Chromebook 的应用。
  * [Zenable](https://zenable.io) - 使用以 Policy as Code 构建的护栏，即时自动修复来自 Cursor、Windsurf 和 Copilot 等工具的输出，以满足你公司的质量和合规标准。免费层级包含每天向 MCP 服务器发起 100 次工具调用，以及通过 GitHub App 每天进行 25 次免费自动化 pull request 审查。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="cdn-and-protection"></a>
## CDN 和防护

  * [bootstrapcdn.com](https://www.bootstrapcdn.com/) - 面向 bootstrap、bootswatch 和 fontawesome.io 的 CDN
  * [CacheFly](https://portal.cachefly.com/signup/free2023) - 每月最多 5 TB 的免费 CDN 流量、19 个核心 PoPs、1 个域名和通用 SSL。
  * [cdnjs.com](https://cdnjs.com/) - 简单。快速。可靠。卓越的内容分发。cdnjs 是一项免费开源的 CDN 服务，受到全球超过 11% 网站的信赖，由 Cloudflare 提供支持。
  * [developers.google.com](https://developers.google.com/speed/libraries/) - Google Hosted Libraries 是为最热门开源 JavaScript 库提供的内容分发网络
  * [Gcore](https://gcorelabs.com/) - 全球内容分发网络，每月免费 1 TB 流量和 1 百万次请求，以及
    免费 DNS 托管
  * [jsdelivr.com](https://www.jsdelivr.com/) - 免费、快速且可靠的开源 CDN。支持 npm、GitHub、WordPress、Deno 等。
  * [Microsoft Ajax](https://learn.microsoft.com/en-us/aspnet/ajax/cdn/overview) - Microsoft Ajax CDN 托管 jQuery 等热门第三方 JavaScript 库，让你轻松将其添加到 Web 应用中
  * [Namecheap Supersonic](https://www.namecheap.com/supersonic-cdn/#free-plan) - 免费 DDoS 防护
  * [ovh](https://www.ovhcloud.com/en-ie/security/ssl-gateway/) - 免费 DDoS 防护和 SSL 证书
  * [PromoProxy](https://promoproxy.net/) - 免费云安全 Web 网关。免费方案包含最多 5 名用户和每天 1 GB 流量。
  * [raw.githack.com](https://raw.githack.com/) - **rawgit.com** 的现代替代品，仅通过 Cloudflare 托管文件
  * [Skypack](https://www.skypack.dev/) - 100% 原生 ES Module JavaScript CDN。每个域名每月免费 1 百万次请求。
  * [statically.io](https://statically.io/) - 面向 Git 仓库 (GitHub、GitLab、Bitbucket)、WordPress 相关资源和图像的 CDN
  * [Stellate](https://stellate.co/) - Stellate 是为你的 GraphQL API 而设的极速可靠 CDN，两个服务免费。
  * [toranproxy.com](https://toranproxy.com/) - 面向 Packagist 和 GitHub 的代理。让 CD 永不失败。个人使用免费，仅限一名开发者，无技术支持
  * [UNPKG](https://unpkg.com/) - 面向 npm 上所有内容的 CDN
  * [weserv](https://images.weserv.nl/) - 图像缓存和调整大小服务。借助全球缓存即时处理图像。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="paas"></a>
## PaaS

  * [ampt.dev](https://getampt.com/) - Ampt 让团队能够在 AWS 上构建、部署和扩展 JavaScript 应用，无需复杂的配置或基础设施管理。免费 Preview 方案包含每小时 500 次调用、每天 2,500 次调用和每月 50,000 次调用。自定义域名仅在付费方案中提供。
  * [anvil.works](https://anvil.works) - 仅使用 Python 进行 Web 应用开发。免费层级提供不限量应用和 30 秒超时限制。
  * [appwrite](https://appwrite.io) - 不限量项目，且项目不会被暂停 (支持 websocket) 的认证服务。免费层级中每个项目提供 1 个数据库、3 个 Bucket 和 5 个函数。
  * [Clever Cloud](https://clever.cloud) - 欧洲的 PaaS，提供自动化部署、自动扩缩容、托管数据库和基于 Git 的工作流。注册时赠送 €20 免费额度，包含提供免费 MySQL 和 PostgreSQL 数据库的受限 DEV 方案，以及 Heptapod 和 FS Buckets 等服务的免费额度。
  * [Choreo](https://wso2.com/choreo/) - AI 原生内部开发者平台即服务。免费层级包含最多 5 个组件和每月 $100 额度。
  * [codenameone.com](https://www.codenameone.com/) - 面向 Java/Kotlin 开发者的开源跨平台移动应用开发工具链。可免费用于商业用途，项目数量不限
  * [Cohesivity](https://cohesivity.ai) - 专为 AI 智能体打造的无头后端和服务。包含托管、数据库、存储、LLM 和第三方 API。支持智能体式注册。免费套餐包含 10 个项目、100K 次边缘请求、10 GB 对象存储、100 封电子邮件，以及每月 5 美元的 AI 和搜索额度。
  * [Daestro](https://daestro.com) - 在云服务商和本地环境中运行计算任务。免费套餐最多包含 10 个并发任务运行、2 个计算实例、可自行托管的计算环境、1 个云服务商、1 个容器注册表和 1 个 cron 作业。
  * [Deplexo](https://deplexo.com/) - 面向开发者的 PaaS，支持通过基于 Git 的部署、自定义域名、自动 HTTPS 和 Dockerfile 部署及托管应用。可运行 Node.js、Python、Go、Java、Rust、PHP、静态网站等。免费套餐包含 1 个应用，配置为 0.25 vCPU、128 MB RAM、250 MB 磁盘和 100 GB 带宽。
  * [domcloud.co](https://domcloud.co) - Linux 托管服务，提供与 GitHub、SSH 和 MariaDB/Postgres 集成的 CI/CD。免费版本提供 1 GB 存储和每月 1 GB 网络流量限额，并且仅限免费域名。
  * [encore.dev](https://encore.dev/) - 使用静态分析提供自动化基础设施、无需样板代码等功能的后端框架。为业余项目提供免费云托管。
  * [EthioDeploy](https://ethiodeploy.com/) - 托管和智能体编程平台，内置 Analytics、Database、GitHub CI/CD、免费子域名、CLI 和 AI 编程智能体。免费套餐允许创建一个项目，提供 256 MB RAM / 0.5 CPU；空闲 30 分钟后休眠；提供 512 MB 数据库，以及默认模型的一次性 100,000 个 token 额度。
  * [faable.com](https://faable.com/) - 自动检测 Python 和 Node.js 框架并部署应用。免费套餐为每个项目提供一个 0.5 CPU / 1 GB RAM 实例、10 GB 带宽、每天 10 次成功部署、自动 SSL 和内置 WAF，以及 OAuth 2.0 / OIDC 身份验证。应用在 2 小时无流量后休眠。服务器位于欧洲。
  * [gigalixir.com](https://gigalixir.com/) - Gigalixir 为 Elixir/Phoenix 应用提供一个永不休眠的免费实例，以及一个免费层 PostgreSQL 数据库，限制为 2 个连接、10, 000 行且不提供备份。
  * [Northflank](https://northflank.com) - 通过功能强大的 UI、API 和 CLI 构建并部署微服务、作业及托管数据库。可从版本控制和外部 Docker 注册表无缝扩展容器。免费套餐包含两个服务、两个 cron 作业和 1 个数据库。
  * [Ownkube](https://ownkube.io) - 面向个人软件的云平台。使用编程智能体部署应用、工作进程、作业和托管数据库，使用预付额度，起价 5 美元且永不过期。免费套餐：Starter 计划在你自己的 AWS 账户中的一个实例上运行所有内容，无需信用卡（实例费用由你支付给 AWS）。
  * [pipedream.com](https://pipedream.com) - 面向开发者的集成平台。可根据任意触发器开发任意工作流。工作流是可[免费运行](https://docs.pipedream.com/pricing/)的代码。无需管理服务器或云资源。
  * [pythonanywhere.com](https://www.pythonanywhere.com/) - 云端 Python 应用托管。初学者账户免费，包含 1 个 Python Web 应用（域名为 your-username.pythonanywhere.com）、512 MB 私有文件存储和一个 MySQL 数据库
  * [Ravion](https://www.ravion.com/) - 通过类似 Git push 的工作流，在你自己的 AWS 账户上部署 Web 服务、数据库等。Individuals 计划对一名用户免费，每月最多包含 50 个模块、2,000 分钟流水线运行时间和价值 20 美元的 AI token。AWS 费用通过 AWS 结算，但可以使用额度和 AWS 免费套餐。
  * [Runsite](https://runsite.app/) - 欧洲 PaaS，支持从 GitHub 自动部署 Web 服务或静态网站（1 个 Web 应用，0.1 vCPU/256 MB，免费）、托管 PostgreSQL 和 Valkey(Redis)（免费 30 天）、事务型电子邮件（每月免费 3,000 封）、兼容 S3 的存储（5 GB/免费），提供启动网站所需的一切。服务器位于德国。
  * [SnapDeploy](https://snapdeploy.dev/) - 在 AWS 上托管 Docker 容器或 GitHub 仓库。免费套餐：最多 4 个容器，每月运行 100 小时，每天部署 10 次。空闲 15 分钟后休眠，并在收到下一个请求时唤醒。无需信用卡。
  * [Staxa](https://staxa.dev/) - 多租户应用托管：每个租户通过 Web 应用或 API 集成，在隔离的 Kubernetes 命名空间中获得自己的应用、数据库、子域名和 TLS。免费套餐包含 2 个租户，每个租户最多 2 个服务（0.5 vCPU、512 MB）；免费应用在空闲 24 小时后休眠。
  * [The Vibe Hosting](https://thevibehosting.com/) - 为编程智能体提供无障碍的 vibe 托管。只需执行一次 curl，即可在几秒内为智能体获取一个带 HTTPS 子域名的 Linux root 主机。免费套餐：经验证的手机号可获得全天候运行的 2 核、512 MB 服务器，无需信用卡。
  * [Uppcoder](https://portal.uppcoder.com/) - 托管在自有基础设施上的全栈开发环境，可选择框架、通过 https 访问数据库引擎，并在编辑器中使用 vscode 和终端。免费套餐：始终在线，2GB 磁盘和 2GB RAM。无需信用卡。
  * [velixir](https://velixir.net/) - 托管于欧盟的 PaaS，可从任意语言（Node.js、Python、Go、Ruby、PHP、Java、Elixir、Rust、.NET 等）的源代码构建 Web 应用，无需 Dockerfile。免费套餐包含一个应用（0.25 vCPU、256 MB RAM），空闲时休眠，支持带 TLS 的自定义域名，无需信用卡。
  * [WunderGraph](https://cloud.wundergraph.com) - 开源平台，可快速构建、交付和管理现代 API。内置 CI/CD、GitHub 集成和自动 HTTPS。最多 3 个项目、1GB 出站流量、每月 300 分钟构建时间，适用于[免费计划](https://wundergraph.com/pricing)
  * [YepCode](https://yepcode.io) - 一体化平台，可在无服务器环境中连接 API 和服务。它兼具 NoCode 工具的敏捷性和优势，以及使用编程语言的全部能力。免费套餐包含[1.000 yeps](https://yepcode.io/pricing/)。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="baas"></a>
## BaaS

  * [Activepieces](https://www.activepieces.com) - 构建自动化流程，在应用后端连接多个应用。例如，在应用触发事件时发送 Slack 消息或向 Google Sheet 添加一行。每月最多免费执行 5,000 个任务。
  * [back4app.com](https://www.back4app.com) - Back4App 是基于 Parse Platform 的易用、灵活且可扩展的后端。
  * [backendless.com](https://backendless.com/) - 面向移动端和 Web 的 BaaS，免费提供 1 GB 文件存储、每月 50,000 条推送通知，以及表格中的 1000 个数据对象。
  * [connectycube.com](https://connectycube.com) - 无限聊天消息、P2P 语音和视频通话、文件附件及推送通知。适用于最多 1000 名用户的应用，免费使用。
  * [convex.dev](https://convex.dev/) - 响应式后端即服务，可托管数据（带关系和可序列化 ACID 事务的文档）、无服务器函数，并通过 WebSockets 向各种客户端推送更新。小型项目免费，最多支持 1M 条记录、每月 5M 次函数调用。
  * [Flutter Flow](https://flutterflow.io) - 无需编写任何代码即可构建 Flutter 应用 UI。还可集成 Firebase。免费计划可完整使用 UI Builder 和免费模板。
  * [getstream.io](https://getstream.io/) - 几小时而非几周内构建可扩展的应用内聊天、消息、视频和音频以及信息流
  * [IFTTT](https://ifttt.ai/) - 自动化你喜爱的应用和设备。免费提供 2 个 Applet
  * [Integrately](https://integrately.com) - 一键自动化繁琐任务。免费提供 100 个任务，15 分钟
  * [LeanCloud](https://leancloud.app/) - 移动后端。免费提供 1GB 数据存储、256MB 实例、每天 3K 次 API 请求和每天 10K 次推送。（API 与 Parse Platform 非常相似）
  * [nhost.io](https://nhost.io) - 面向 Web 和移动应用的无服务器后端。免费计划包含 PostgreSQL、GraphQL (Hasura)、身份验证、存储和无服务器函数。
  * [onesignal.com](https://onesignal.com/) - 无限量免费推送通知。每月可发送 10,000 封电子邮件，联系人数量不限，并可使用 Auto Warm Up。
  * [paraio.com](https://paraio.com) - 提供灵活身份验证、全文搜索和缓存的后端服务 API。一个应用免费，提供 1GB 应用数据。
  * [pubnub.com](https://www.pubnub.com/) - 每月最多 1 百万条消息和 100 台每日活跃设备可免费使用推送通知
  * [pusher.com](https://pusher.com/beams) - 为每月最多 2000 名活跃用户提供免费、无限量的推送通知。适用于 iOS 和 Android 设备的单一 API。
  * [simperium.com](https://simperium.com/) - 即时、自动地在各处传输数据，支持多平台，无限发送和存储结构化数据，每月最多 2,500 名用户
  * [snill.ai](https://snill.ai) - AI 无代码平台，可将自然语言描述转化为完整业务系统，包含关系数据库、仪表板、工作流、REST API 和 webhooks。个人用户免费计划包含 2 个应用、1,000 条记录和每天 10 次 AI 请求。
  * [Supabase](https://supabase.com) - 开源 Firebase 替代方案，用于构建后端。免费计划提供身份验证、实时数据库和对象存储。
  * [tyk.io](https://tyk.io/) - API 管理，提供身份验证、配额、监控和分析。提供免费云服务
  * [zapier.com](https://zapier.com/) - 连接你使用的应用以自动化任务。每 15 分钟执行五个 zap，每月 100 个任务
更新时间、五个活跃自动化流程、webhooks。


**[⬆️ 返回顶部](#table-of-contents)**

<a id="low-code-platform"></a>
## 低代码平台

  * [appsmith](https://www.appsmith.com/) - 低代码项目，用于构建管理面板、内部工具和仪表板。可集成 15+ 个数据库和任意 API。
  * [BudiBase](https://budibase.com/) - Budibase 是一个开源低代码平台，可在几分钟内创建内部应用。支持 PostgreSQL、MySQL、MSSQL、MongoDB、Rest API、Docker、K8s
  * [Clappia](https://www.clappia.com) - 低代码平台，专为构建业务流程应用而设计，提供可定制的移动和 Web 应用。具有拖放界面、离线支持、实时位置跟踪以及与各种第三方服务集成等功能
  * [lil'bots](https://www.lilbots.io/) - 在线编写并运行脚本，可使用 OpenAI、Anthropic、Firecrawl 等免费内置 API。非常适合构建 AI 智能体、内部工具并与团队分享。免费套餐每月可完整使用 API、AI 编程助手和 10,000 次执行额度。
  * [manubes](https://www.manubes.com) - 功能强大的无代码云平台，专注于工业生产管理。一个用户每月可免费使用 1 百万次工作流活动（[也提供德语版](https://www.manubes.de)）。
  * [Mendix](https://www.mendix.com/) - 面向企业的快速应用开发，提供不限数量、支持全部用户的沙盒环境，每个应用有 0.5 GB 存储和 1 GB RAM。此外，免费套餐也允许使用 Studio 和 Studio Pro IDE。
  * [outsystems.com](https://www.outsystems.com/) - 面向本地或云端的企业 Web 开发 PaaS，免费“个人环境”套餐允许无限量代码，并提供最多 1 GB 数据库
  * [ReTool](https://retool.com/) - 用于构建内部应用的低代码平台。Retool 高度可扩展。只要能用 JavaScript 和 API 编写，就能在 Retool 中实现。免费套餐每月最多允许五名用户，应用和 API 连接数量不限。
  * [ToolJet](https://www.tooljet.com/) - 用于构建业务应用的可扩展低代码框架。可连接数据库、云存储、GraphQL、API 端点、Airtable 等，并使用拖放式应用构建器构建应用。
  * [UI Bakery](https://uibakery.io) - 低代码平台，可更快构建自定义 Web 应用。支持通过拖放构建 UI，并可使用 JavaScript、Python 和 SQL 进行高度定制。提供云端和自托管两种方案。最多 5 名用户免费。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="web-hosting"></a>
## Web 托管

  * [Alwaysdata](https://www.alwaysdata.com/) - 免费提供 1 GB Web 托管，支持 MySQL、PostgreSQL、RabbitMQ、.NET、Deno、Elixir、Go、Java、Lua、Node.js、PHP、Python、Ruby、Rust。支持自定义 Web 服务器，可通过 FTP、WebDAV 和 SSH 访问。包含邮箱、邮件列表和应用安装程序。免费计划不支持自定义域名。
  * [Awardspace.com](https://www.awardspace.com) - 免费 Web 托管 + 免费短域名、PHP、MySQL、应用安装程序、邮件发送且无广告。
  * [boomurl](https://boomurl.com) - 将静态网站（HTML/Markdown/图片/PDF 或整个文件夹）发布到即时生成的 HTTPS URL，无需账户；免费套餐会显示小型横幅。支持自定义域名。
  * [Bubble](https://bubble.io/) - 无代码即可通过可视化编程构建 Web 和移动应用，免费版带有 Bubble 品牌标识。
  * [dAppling Network](https://www.dappling.network/) - 面向 Web3 前端的去中心化 Web 托管平台，专注于提高正常运行时间和安全性，并为用户提供额外的访问入口。
  * [DigitalOcean](https://www.digitalocean.com/pricing) - 在 App Platform Starter 层免费构建和部署三个静态网站。
  * [FreeFlarum](https://freeflarum.com/) - 社区驱动的免费 Flarum 托管，最多支持 250 名用户（捐赠后可移除页脚水印）。
  * [Harvis.dev](https://harvis.dev) - 通过 CLI（`npx harvis`）托管静态网站，无需配置文件或构建步骤。包含免费子域名、免费表单提交集合、GitHub Actions 集成、CloudFlare CDN 和免费 SSL。
  * [Koyeb](https://www.koyeb.com/) - 无服务器平台，免费 Hobby 计划每月提供 550 个免费计算小时（512 MB RAM 免费层）、1 个免费 PostgreSQL 数据库和自定义域名 SSL。
  * [MDB GO](https://mdbgo.com/) - 一个项目免费托管，容器 TTL 为两周，每个项目 500 MB RAM，SFTP 和 1G 磁盘空间。
  * [Mirin](https://mirin.com) - 面向小型企业的网站平台和托管服务，提供 AI 网站构建器和可视化编辑器。免费提供首页重新设计；免费计划包含 1 个托管网站（地址为 mymirin.com）、最多 3 个页面、可视化编辑，以及每 30 天 10 个 AI 额度，并带有 Made with Mirin 标识（无需信用卡）。
  * [Neocities](https://neocities.org) - 静态托管，免费提供 1 GB 存储和 200 GB 带宽。
  * [Netlify](https://www.netlify.com/) - 构建、部署并托管静态网站/应用，每月免费提供 300 个额度（相当于 30 GB 带宽）。
  * [Pagehaus](https://pagehaus.app) - 用于普通 HTML 网站的托管，可通过 SFTP 或浏览器上传。免费计划：1 个网站、250 MB 存储、每月 20 GB 传输量、pagehaus.site 子域名上的 HTTPS、联系表单、Server Side Includes 和无 Cookie 分析。永不过期，无需信用卡。
  * [PandaStack](https://www.pandastack.io/) - 面向开发者的生态系统，提供不同形式的 Web 托管（静态 Web 托管、基于容器的 Web 托管、WordPress 以及其他多种可一键使用的托管应用）。提供一个免费 Web 托管（静态或容器化）和一个免费数据库，每月 100GB 带宽和 300 分钟构建时间。
  * [pantheon.io](https://pantheon.io/) - Drupal 和 WordPress 托管、自动化 DevOps 及可扩展基础设施。开发者和机构可免费使用。不支持自定义域名。
  * [Qoddi](https://qoddi.com) - 类似 Heroku 的 PaaS 服务，采用面向开发者的方法并提供全套功能。免费套餐适用于静态资源、预发布环境和开发者应用。
  * [readthedocs.com](https://readthedocs.com/) - 免费文档托管，提供版本控制、PDF 生成等功能
  * [Reliant](https://reliantlabs.io) - 按照生产环境最佳实践托管、监控和部署服务。跟踪、持续分析、指标和日志均已内置，并与每次发布相关联，支持按需识别并自动回滚。每个组织提供一个免费静态网站、1 GiB 存储、每月 10 GiB 流量、带 HTTPS 的 CDN、自定义域名，无需信用卡，可通过开源 forge CLI 部署。
  * [render.com](https://render.com) - 统一云平台，用于构建和运行应用及网站，提供免费 SSL、全球 CDN、私有网络、自动从 Git 部署，以及完全免费的 Web 服务、数据库和静态网页计划。
  * [Revdoku](https://revdoku.com/) — 直接从 ChatGPT、Claude、Codex 和其他 AI 智能体发布文件、报告和自定义微型网站，作为公开网站或受密码保护的网站。免费套餐：2GB 存储、2 个在线网站/应用、1 个数据库（25 MB）、3 个 AI 连接、每个存储桶 1k 个文件（每个文件 100 MB）和基础分析。
  * [ShipStatic](https://shipstatic.com) - AI 智能体可自行驱动的静态托管：执行 `npx @shipstatic/ship ./dist` 即可上线网站，无需安装、注册、仓库或构建。还提供 MCP、SDK 和 API。免费账户永久保留网站，提供自动 HTTPS、全球边缘交付和不限量带宽；自定义域名需付费。
  * [SourceForge](https://sourceforge.net/) - 免费查找、创建和发布开源软件
  * [surge.sh](https://surge.sh/) - 面向前端开发者的静态 Web 发布。网站数量不限，支持自定义域名
  * [tilda.cc](https://tilda.cc/) - 1 个网站、50 个页面、50 MB 存储，仅可使用 170 多个可用区块中的主要预定义区块，不提供字体、favicon 和自定义域名
  * [Vercel](https://vercel.com/) - 构建、部署并托管 Web 应用，提供免费 SSL、全球 CDN，以及每次 `git push` 都生成的独特预览 URL。非常适合 Next.js 和其他静态网站生成器。
  * [Versoly](https://versoly.com/) - 面向 SaaS 的网站构建器：网站数量不限、70+ 个区块、五个模板、自定义 CSS、favicon、SEO 和表单。不支持自定义域名。
* [Stormkit](https://www.stormkit.io) - 可自行托管的 Vercel 替代方案，用于构建、托管和部署现代前端及 JavaScript 应用。免费计划包含 1 个应用、50 GB 带宽、无限自定义域名和免费 SSL。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="dns"></a>
## DNS

  * [1.1.1.1](https://developers.cloudflare.com/1.1.1.1/) - 免费公共 DNS 解析器，由 Cloudflare 提供，快速且安全（加密 DNS 查询）。可用于绕过互联网服务商的 DNS 屏蔽、防止 DNS 查询被窥探，以及[屏蔽成人内容和恶意软件](https://developers.cloudflare.com/1.1.1.1/1.1.1.1-for-families)。还可[通过 API](https://developers.cloudflare.com/1.1.1.1/encrypted-dns/dns-over-https/make-api-requests)使用。注意：这只是 DNS 解析器，不是 DNS 托管商。
  * [1984.is](https://www.1984.is/product/freedns/) - 免费 DNS 服务，包含 API 及许多其他免费 DNS 功能。
  * [cloudns.net](https://www.cloudns.net/) - 免费 DNS 托管，最多支持 1 个域名和 50 条记录
  * [deSEC](https://desec.io) - 支持 API 的免费 DNS 托管，注重安全性。运行于开源软件之上，并由 [SSE](https://www.securesystems.de/) 提供支持。
  * [dns.he.net](https://dns.he.net/) - 支持动态 DNS 的免费 DNS 托管服务
  * [dnspod.com](https://www.dnspod.com/) - 免费 DNS 托管。
  * [DNSvivo](https://dnsvivo.com/) - 免费托管 DNS，支持自动故障转移、加权负载均衡和动态 DNS（DDNS）。包含 2 个域名、从 5 个位置监控的 5 个 IP 地址，以及 3 条 DDNS 记录。
  * [duckdns.org](https://www.duckdns.org/) - 免费套餐最多支持 5 个域名的 DDNS。提供各种配置方案的指南。
  * [Dynv6.com](https://dynv6.com/) - 免费 DDNS 服务，支持 [API](https://dynv6.com/docs/apis) 和大量 DNS 记录类型的管理（如 CNAME、MX、SPF、SRV、TXT 等）。
  * [freedns.afraid.org](https://freedns.afraid.org/) - 免费 DNS 托管。同时基于众多公共用户[贡献的域名](https://freedns.afraid.org/domain/registry/)提供免费子域名。注册后从“Subdomains”菜单获取免费子域名。
  * [Glauca](https://docs.glauca.digital/hexdns/) - 免费 DNS 托管，最多支持 3 个域名，并支持 DNSSEC
  * [Hetzner](https://www.hetzner.com/dns-console) - Hetzner 提供的免费 DNS 托管，支持 API。
  * [huaweicloud.com](https://www.huaweicloud.com/intl/en-us/product/dns.html) - Huawei 提供的免费 DNS 托管
  * [luadns.com](https://www.luadns.com/) - 免费 DNS 托管，支持三个域名，所有功能均有合理限制
  * [namecheap.com](https://www.namecheap.com/domains/freedns/) - 免费 DNS。域名数量不限
  * [nextdns.io](https://nextdns.io) - 基于 DNS 的防火墙，每月免费提供 300K 次查询
  * [noip.at](https://noip.at/) - 无需注册的免费 DDNS 服务，无跟踪、日志记录或广告。域名数量不限。
  * [noip](https://www.noip.com/) - 动态 DNS 服务，免费支持最多 3 个主机名，每 30 天确认一次
  * [Nomadns](https://nomadns.net) - 免费开源 DDNS 服务。每个账户 3 个子域名，每个子域名最多 10 个设备主机名，支持 IPv4/IPv6、HTTPS 更新、DNSSEC 和 ACME DNS-01。
  * [nip.io](https://nip.io/) - 免费 DNS 服务，查询包含嵌入式 IP 地址的主机名时，会返回该 IP 地址。
  * [zilore.com](https://zilore.com/en/dns) - 免费 DNS 托管，支持 5 个域名。
  * [zoneedit.com](https://www.zoneedit.com/free-dns/) - 支持动态 DNS 的免费 DNS 托管。
  * [Zonomi](https://zonomi.com/) - 提供即时 DNS 传播的免费 DNS 托管服务。免费计划：1 个 DNS 区域（域名），最多 10 条 DNS 记录。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="domain"></a>
## 域名

  * [DigitalPlat](https://domain.digitalplat.org) - 免费子域名。
  * [DNSHE](https://www.dnshe.com/) - 跨多个域名后缀提供免费子域名注册，支持自定义名称服务器。
  * [isroot.in](https://isroot.in) - 免费 isroot.in 子域名。
  * [pp.ua](https://nic.ua/) - 免费 pp.ua 子域名。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="iaas"></a>
## IaaS

  * [4EVERLAND](https://www.4everland.org/) - 兼容 AWS S3，支持 API、界面操作、CLI 和其他上传方式，可安全、便捷、高效地从 IPFS 和 Arweave 网络上传和存储文件。注册用户可免费获得 6 GB IPFS 存储和 300MB Arweave 存储。任何小于 150 KB 的 Arweave 文件上传均免费。
  * [backblaze.com](https://www.backblaze.com/b2/) - Backblaze B2 云存储。免费提供 10 GB（类似 Amazon S3）的对象存储，永久有效
  * [filebase.com](https://filebase.com/) - 由区块链驱动的兼容 S3 的对象存储。免费提供 5 GB 存储，永久有效。
  * [InstaBox](https://instabox.sh/) - 面向 AI 智能体和开发者的云端 Linux 机器，运行于预装 Docker 和常用工具链的 Firecracker microVM 上。免费计划：1 台 4 vCPU / 8 GiB 机器、20 GiB 磁盘、5 个快照和每月 100 GiB 出站流量，无需信用卡。不属于持久 VPS：免费机器空闲 30 分钟后暂停，每次会话最多运行 8 小时。
  * [Modal](https://modal.com) - AI 驱动的 IaaS，提供充足的计算和存储；每月提供 30 美元的免费额度（某些账户可能限制为 5 美元）
  * [Out Plane](https://outplane.com) - 面向编程智能体的云沙盒（Hangars），以及位于德国的应用托管。免费提供 Hangars，即可运行 Claude Code、Codex 和 Cursor 等智能体的云端机器，无需信用卡；智能体使用你自己的计划或 API 密钥。应用托管需付费，起价为每月 9 美元，并提供 14 天免费试用。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="managed-data-services"></a>
## 托管数据服务

  * [8base.com](https://www.8base.com/) - 8base 是面向 JavaScript 开发者的全栈低代码开发平台，构建于 MySQL、GraphQL 和无服务器后端即服务之上。它让你可以使用 UI 应用构建器快速开始构建 Web 应用并快速扩展。免费套餐包含：行数 2,500、存储 500、无服务器计算 1Gb/h，以及客户端应用用户 5。
  * [airtable.com](https://airtable.com/) - 看起来像电子表格，但其实是关系数据库；数据库数量不限，每个数据库 1,200 行，每月 1,000 次 API 请求
  * [Aiven](https://aiven.io/) - Aiven 在其开源数据平台上提供免费的 PostgreSQL 和 Valkey（兼容 Redis）计划。单节点、1 个 CPU、1GB RAM 和 1GB 存储。可轻松迁移到更高阶计划或跨云迁移。
  * [BackupDrill](https://backupdrill.com) - 将 Supabase 项目备份到你自己的 S3/R2/B2 存储桶，然后运行计划恢复演练以验证备份可恢复。免费计划为一个项目提供每周备份，并在首次备份时提供一次恢复演练。
  * [CockroachDB Cloud](https://www.cockroachlabs.com/pricing/) - 免费层每月提供 50 百万 RUs 和 10 GiB 存储（价值相当于 15 美元）。([什么是请求单元](https://docs.cockroachlabs.com/docs/cockroachcloud/metrics-request-units))
  * [codehooks.io](https://codehooks.io/) - 易用的 JavaScript 无服务器 API/后端和 NoSQL 数据库服务，提供函数、类似 MongoDB 的查询、键值查找、作业系统、实时消息、工作进程队列、强大的 CLI 和基于 Web 的数据管理器。免费计划提供 5GB 存储和每分钟 60 次 API 调用。包含 2 名开发者。无需信用卡。
  * [Couchbase Capella](https://www.couchbase.com/products/capella/) - 部署永久免费层的全托管数据库集群，包含 1 个节点和 8GB 存储，面向开发者构建从 IoT 到 AI 的下一代应用
  * [CrateDB](https://cratedb.com/) - 用于实时分析的分布式开源 SQL 数据库。[免费层 CRFREE](https://crate.io/lp-crfree)：单节点，2 个 CPU、2 GiB 内存和 8 GiB 存储。每个组织 1 个集群，无需支付方式。
  * [filess.io](https://filess.io) - filess.io 是一个平台，可免费创建 2 个数据库，每个数据库最多 10 MB，支持以下 DBMS：MySQL、MariaDB、MongoDB 和 PostgreSQL。
  * [InfluxDB](https://www.influxdata.com/) - 时序数据库，每 5 分钟最多免费写入 3MB、读取 30MB，并提供 10,000 个基数序列
  * [Layerbase](https://layerbase.com/) - 提供 2 个免费托管数据库，可选择 Postgres、MariaDB、Redis、Valkey、DuckDB、SQLite、libSQL 和 TypeDB。全部支持 TLS。免费可使用 8 个引擎中的第 7 分支，每个数据库 1 个分支，免费层吞吐量限制为 10 GB/天、50 GB/周、150 GB/月。更高层级可使用 10 个额外引擎，不设计量限制。
  * [MemCachier](https://www.memcachier.com/) - 托管 Memcache 服务。最多 25MB、1 个代理服务器和基础分析免费
  * [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) - 免费层提供 512 MB
  * [Neo4j Aura](https://neo4j.com/cloud/aura/) - 托管原生图数据库管理系统及分析平台，提供 Cypher 查询语言和 REST API。图规模有限制（200k 节点、400k 关系）。
  * [Neon](https://neon.com) - 托管 Postgres，每个项目 0.5 GB 存储、100 个项目、每个项目 10 个分支、每个项目每月 100 CU-hours 计算时间，可自动扩展至最多 2 CU，闲置 5 分钟后自动缩容至零。包含每个项目 5 GB 且随数据库分支的兼容 S3 对象存储。每个项目 5 GB 网络传输，并在所有产品间共享。
  * [Nile](https://www.thenile.dev/) - 面向 B2B 应用的 Postgres 平台。数据库数量不限，始终可用且不停机，共提供 1GB 存储、50 百万查询 token、自动扩展和无限向量嵌入
  * [Prisma Postgres](https://prisma.io/postgres) - 构建于 unikernel 之上、运行在裸金属上的超快托管 Postgres（PostgreSQL 17），无冷启动。免费计划包含 1.01 GB 存储、每月 200k 次操作和 50 个数据库，无需信用卡。可与任何 Postgres 客户端或 ORM 配合使用。
  * [Qdrant](https://qdrant.tech/) - 用于嵌入数据的向量数据库，单节点集群提供 0.5 vCPU、1GB RAM 和 4GB 磁盘。
  * [Raff](https://rafftechnologies.com/products/managed-databases) - 托管 PostgreSQL、MySQL 和 Valkey，每个账户免费提供 1 个数据库且永不过期，提供 1 vCPU、1 GB RAM 和 2 GB 存储（Valkey 为 512 MB 内存），PostgreSQL 支持 20 个直连和 200 个连接池连接，每个数据库均启用 TLS，闲置 7 天后暂停，并在约 1 分钟内恢复。不收取出站流量费。
  * [restdb.io](https://restdb.io/) - 快速直观的 NoSQL 云数据库服务。使用 restdb.io 可获得 schema、关系、自动生成的 REST API（带类似 MongoDB 的查询），以及高效的多用户管理界面来处理数据。免费计划允许 3 名用户、2500 条记录，以及每秒 1 次 API 请求。
  * [ReviveDB](https://revivedb.dev/) - Supabase 应用的回退方案。ReviveDB 保留数据库的恢复点，以及 Auth、Storage 文件、Edge Functions 和受支持的项目配置，并且只有在数据库已从备份恢复并完成对比后，才将该备份视为就绪。免费计划覆盖一个项目，提供每周备份和三个恢复点。
  * [SeaTable](https://seatable.com/) - 由 Seafile 团队打造的灵活、类电子表格的数据库。表格数量不限、2,000 行、1 个月版本控制，最多 25 名团队成员。
  * [skyvia.com](https://skyvia.com/) - 云数据平台提供免费层，在测试阶段所有计划完全免费
  * [StackBy](https://stackby.com/) - 集电子表格灵活性、数据库能力和与常用业务应用内置集成的工具。免费计划包含不限用户数、十个 stack，以及每个 stack 2GB 附件。
  * [Tinybird](https://tinybird.co) - 无服务器托管 ClickHouse，可通过 HTTP 进行无连接的数据摄入，并允许将 SQL 查询发布为托管 HTTP API。免费层无时间限制，提供 10GB 存储 + 每天 1000 次 API 请求。
  * [Turso by ChiselStrike](https://turso.tech/) - Turso 是以边缘数据库形式呈现的 SQLite 开发者体验。Turso 提供永久免费的入门计划、9 GB 总存储、最多 500 个数据库、最多 3 个位置、每月 1 十亿次行读取，以及基于 SQLite 的本地开发支持。
  * [Upstash](https://upstash.com/) - 无服务器 Redis，免费层每月最多 500K 命令、数据库最大 256MB、20 个并发连接

**[⬆️ 返回顶部](#table-of-contents)**

<a id="tunneling-webrtc-web-socket-servers-and-other-routers"></a>
## 隧道、WebRTC、Web Socket 服务器及其他路由

  * [cname.dev](https://cname.dev/) - 免费且安全的动态反向代理服务。
  * [conveyor.cloud](https://conveyor.cloud/) - Visual Studio 扩展，用于将 IIS Express 暴露到本地网络或通过隧道暴露到公共 URL。
  * [Expose](https://expose.dev/) - 通过安全隧道暴露本地站点。免费计划包含一台欧盟服务器、随机子域名和单用户。
  * [Hamachi](https://www.vpn.net/) - LogMeIn Hamachi 是一种托管 VPN 服务，可让你安全地将类局域网扩展到分布式团队，免费计划允许最多 5 人使用不限数量的网络
  * [Hookdeck](https://hookdeck.com/pricing) - 从任何地方开发、测试和监控 webhooks。每月 100K 请求和 100K 次尝试，保留 3 天。
  * [localhost.run](https://localhost.run/) - 通过隧道将本地运行的服务器暴露到公共 URL。
  * [localtonet](https://localtonet.com/) - 支持 HTTP、TLS、TCP、UDP、文件服务器（默认、SFTP、WebDAV）和代理隧道（HTTP、SOCKS5、Shadowsocks、VLESS）的多协议隧道。免费计划：1 条隧道、每月 1GB 带宽、30 分钟超时（HTTP 隧道除外）。
  * [localtunnel](https://theboroer.github.io/localtunnel-www/) - 通过隧道将本地运行的服务器暴露到公共 URL。提供免费托管版本和[开源版本](https://github.com/localtunnel/localtunnel)。
  * [LocalXpose](https://localxpose.io) - 反向代理，可将你的本地主机服务器暴露到互联网。免费计划的隧道存活时间为 15 分钟。
  * [ngrok.com](https://ngrok.com/) - 通过隧道将本地运行的服务器暴露到公共 URL。
  * [Pinggy](https://pinggy.io) - 用一条命令为本地主机获取公共 URL，无需下载。支持 HTTPS / TCP / TLS 隧道。免费计划的隧道存活时间为 60 分钟。
  * [Radmin VPN](https://www.radmin-vpn.com/) - 通过启用 VPN 的类局域网连接多台计算机。对等端数量不限。（Hamachi 替代方案）
  * [serveo](https://serveo.net/) - 将本地服务器暴露到互联网。无需安装、无需注册。免费子域名，无限制。
  * [stun:global.stun.twilio.com:3478?transport=udp](stun:global.stun.twilio.com:3478?transport=udp) - Twilio STUN
  * [stun:stun.l.google.com:19302](stun:stun.l.google.com:19302) - Google STUN
  * [Tailscale](https://tailscale.com/) - 零配置 VPN，使用开源 WireGuard 协议。可安装在 MacOS、iOS、Windows、Linux 和 Android 设备上。个人使用免费计划支持 100 台设备和三名用户。
  * [webhookrelay.com](https://webhookrelay.com) - 管理、调试、分发并代理所有 webhooks，指向公共或内部（即 localhost）目的地。还可通过获取公共 HTTP 端点（`https://yoursubdomain.webrelay.io <----> http://localhost:8080`）在隧道中暴露运行于私有网络内的服务器。
  * [Xirsys](https://www.xirsys.com/pricing/) - 无限 STUN 使用 + 每月 500 MB TURN 带宽，带宽受限，单一地理区域。
  * [ZeroTier](https://www.zerotier.com) - 开源的托管虚拟以太网即服务。免费计划支持 25 个客户端的不限数量端到端加密网络。提供桌面/移动/NA 客户端；Web 界面可用于配置自定义路由规则，并在私有网络上批准新的客户端节点

**[⬆️ 返回顶部](#table-of-contents)**

<a id="issue-tracking-and-project-management"></a>
## 问题追踪与项目管理

  * [acunote.com](https://www.acunote.com/) - 面向最多 5 名团队成员的免费项目管理与 SCRUM 软件
  * [AgileHero](https://agilehero.io/) - 一体化项目管理工具。免费计划为 2 名用户提供看板、backlog、epic、估算扑克、MCP 服务器、REST API 和 webhooks。
  * [Archboard](https://getarchboard.app/) - 可由团队和 AI 智能体实时编辑的架构图工具。免费计划：1 个席位、3 张图表、所有内置节点包，以及与 AI 智能体（MCP）实时协作编辑。
  * [asana.com](https://asana.com/) - 含协作者的私人项目可免费使用
  * [Backlog](https://backlog.com) - 团队发布优秀项目所需的一切都在一个平台。免费计划提供 1 个项目，包含十名用户和 100MB 存储。
  * [Basecamp](https://basecamp.com/personal) - 待办清单、里程碑管理、类论坛的消息、文件共享和时间跟踪。最多 3 个项目、20 名用户和 1GB 存储空间。
  * [bitrix24.com](https://www.bitrix24.com/) - 内网与项目管理工具。免费计划为不限数量用户提供 5GB 空间。
  * [cacoo.com](https://cacoo.com/) - 在线实时图表：流程图、UML、网络图。免费版每张图最多 15 名用户，25 张工作表
  * [clickup.com](https://clickup.com/) - 项目管理。提供带云存储的免费高级版本。支持移动应用和 Git 集成。
  * [Clockify](https://clockify.me) - 时间跟踪和工时表应用，可跨项目跟踪工作时间。用户数量不限，永久免费。
  * [Cloudcraft](https://cloudcraft.co/) - 使用 Cloudcraft 可视化设计器在几分钟内设计专业架构图，针对 AWS 优化，并包含可显示实时数据的智能组件。免费计划为单一用户提供无限私有图表。
  * [Confluence](https://www.atlassian.com/software/confluence) - Atlassian 的内容协作工具，帮助团队高效协作和共享知识。最多 10 名用户免费。
  * [Crosswork](https://crosswork.app/) - 灵活的项目管理平台。最多 3 个项目、不限用户数、1 GB 存储，免费。
  * [diagrams.net](https://app.diagrams.net/) - 在线图表，可存储在 Google Drive、OneDrive 或 Dropbox 中。所有功能和存储层级均免费
  * [easyretro.io](https://www.easyretro.io/) - 简单直观的冲刺回顾工具。免费计划提供 3 个公共看板，每个看板每月 1 次调查。
  * [freedcamp.com](https://freedcamp.com/) - 任务、讨论、里程碑、时间跟踪、日历、文件和密码管理器。免费计划提供不限项目数、不限用户数和不限文件存储。
  * [GForge](https://gforge.com) - 面向复杂项目的项目管理与问题追踪工具集，提供自托管和 SaaS 两种选择。SaaS 免费计划为前五名用户提供免费服务，并对开源项目免费。
  * [gleek.io](https://www.gleek.io) - 面向开发者的免费描述转图表工具。使用你的关键字即可创建非正式的 UML 类图、对象图或实体关系图。
  * [GraphQL Inspector](https://github.com/marketplace/graphql-inspector) - GraphQL Inspector 输出两个 GraphQL schema 之间的变更列表。每个差异都会被精确说明，并标记为破坏性、非破坏性或危险性变更。
  * [Helploom](https://helploom.com) - 客户支持软件，在永久免费计划中提供在线聊天。简单、轻量且美观。安装只需复制粘贴一段脚本。由开发者打造。
  * [HeyRetro](https://heyretro.io/) - 实时冲刺回顾平台，支持投票、计时器、调查、访客协作和破冰游戏。永久免费计划包含每月一个看板、匿名调查和访客链接分享。
  * [Hygger](https://hygger.io) - 项目管理平台。免费计划提供不限用户数、项目数和看板数，并提供 100 MB 存储。
  * [Ilograph](https://www.ilograph.com/) - 交互式图表，允许用户从多个视角和不同细节层级查看基础设施。图表可用代码表达。免费层提供不限数量私有图表，最多 3 名查看者。
  * [Jira](https://www.atlassian.com/software/jira) - 许多企业环境中使用的高级软件开发项目管理工具。最多 10 名用户免费。
  * [kan.bn](https://kan.bn/) - 功能强大且灵活的看板应用，帮助你在一个地方组织工作、跟踪进度并交付成果。免费计划支持最多 1 名用户使用不限看板、不限列表和不限卡片。
  * [kanbanflow.com](https://kanbanflow.com/) - 基于看板的项目管理。提供更多选项的免费高级版本
  * [kanbantool.com](https://kanbantool.com/) - 基于看板的项目管理。免费计划提供两个看板和两名用户，不包含附件或文件。
  * [Kitemaker.co](https://kitemaker.co) - 贯穿产品开发全流程进行协作，并可跨 Slack、Discord、Figma 和 Github 跟踪工作。用户和空间数量不限。免费计划最多 250 个工作项。
  * [Kiter.app](https://www.kiter.app/) - 让任何人都能整理求职过程并跟踪面试、机会和联系人。强大的 Web 应用和 Chrome 扩展。完全免费。
  * [Kumu.io](https://kumu.io/) - 关系图谱，支持动画、装饰、筛选器、聚类、电子表格导入等。免费层允许不限数量的公开项目。图规模不限。学生可免费使用私有项目。若不希望文件公开在线，可使用沙盒模式（上传、编辑、下载、丢弃）。
  * [leiga.com](https://www.leiga.com/) - Leiga 是一款利用 AI 自动管理项目的 SaaS 产品，帮助团队保持专注并释放巨大潜力，确保项目按计划推进。最多 10 名用户免费，提供 20 个自定义字段、2GB 存储空间、AI 视频录制（每个视频最多 5 分钟）、每月每人 20 次自动化运行。
  * [Linear](https://linear.app/) - 界面简洁的问题追踪工具。不限成员数量，免费提供最大 10MB 的文件上传，以及 250 个问题（不含归档）
  * [Lucidchart](https://www.lucidchart.com/) - 具有协作功能的在线图表工具。免费计划提供三个可编辑文档、100 个专业模板和基础协作功能。
  * [MeisterTask](https://www.meistertask.com/) - 面向团队的在线任务管理。最多 3 个项目和不限项目成员数免费。
  * [myspec.dev](https://myspec.dev/) - 规范驱动开发（SDD）架构工具，可采访开发者并生成结构化的 4 文件规范包，支持 MCP 服务器集成。免费层覆盖 20 个项目和 100 个规范文件。
  * [nTask](https://www.ntaskmanager.com/) - 项目管理软件，支持团队协作、规划、分析和日常任务管理。基础计划永久免费，提供 100 MB 存储和五名用户/团队。支持不限工作空间、会议、分配、工时表和问题追踪。
  * [Plane](https://plane.so/) - Plane 是一款简单、可扩展的开源项目及产品管理工具。不限成员数量，免费提供最大 5MB 文件上传和 1000 个问题。
  * [planitpoker.com](https://www.planitpoker.com/) - 免费在线规划扑克（估算工具）
  * [point.poker](https://www.point.poker/) - 在线规划扑克（基于共识的估算工具）。不限用户数、团队、会话、轮次和投票，免费使用。无需注册。
  * [Pulse.red](https://pulse.red) - 面向项目的免费极简时间跟踪和工时表应用。
  * [ScrumFast](https://www.scrumfast.com) - 界面非常直观的 Scrum 看板，最多 5 名用户免费。
  * [Sflow](https://sflow.io) - sflow.io 是为敏捷软件开发、市场营销、销售和客户支持构建的项目管理工具，尤其适合外包和跨组织协作项目。免费计划支持最多 3 个项目和五名成员。
  * [Shake](https://www.shakebugs.com/) - 移动应用的应用内缺陷报告和反馈工具。免费计划为每个应用每月提供十条缺陷报告。
  * [Shortcut](https://shortcut.com/) - 项目管理平台。最多 10 名用户永久免费。
  * [Suggix](https://www.suggix.com/) - 反馈、路线图和变更日志工具；免费计划提供不限路线图和变更日志功能，外加 1 个反馈看板、100 条反馈、1 名管理员和不限最终用户。
  * [taiga.io](https://taiga.io/) - 面向初创公司和敏捷开发者的项目管理平台，开源项目免费
  * [taskade.com](https://www.taskade.com/) - 实时协作的待办清单和团队大纲。免费计划提供 1 个工作空间，包含不限任务和项目；1GB 文件存储；1 周项目历史；每次视频会议五名参会者。
  * [teamwork.com](https://teamwork.com/) - 项目管理与团队聊天。五名用户和两个项目免费。提供高级计划。
  * [teleretro.com](https://www.teleretro.com/) - 简单有趣的回顾工具，提供破冰话题、gif 和表情。免费计划包含三次回顾和不限成员数。
  * [Tenzu](https://tenzu.net/) - 面向敏捷团队的轻量级项目管理工具。该 SaaS 依赖免费捐赠；用户随时可以选择支付 0，且没有功能付费墙 {[更多详情](https://tenzu.net/pricing/)}
  * [titanapps.io](https://titanapps.io/) - 面向 Jira 和 monday.com 的生产力工具，在问题/任务中提供结构化清单、模板和审批。为小型团队提供免费计划。
  * [todoist.com](https://todoist.com/) - 协作式和个人任务管理。免费计划包含：5 个活跃项目、项目中五名用户、最大 5MB 文件上传、三个过滤器，以及一周活动历史。
  * [Toggl](https://toggl.com/) - 提供两款免费生产力工具。[Toggl Track](https://toggl.com/track/) 是面向自由职业者的时间管理和跟踪应用，免费计划提供无缝的时间跟踪和报告。它提供不限跟踪记录、项目、客户、标签、报告等。而 [Toggl Plan](https://toggl.com/plan/) 是任务规划工具，为独立开发者的免费计划提供不限任务、里程碑和时间线。
  * [trello.com](https://trello.com/) - 基于看板的项目管理。不限个人看板，10 个团队看板。
  * [Tweek](https://tweek.so/) - 简单的每周待办日历与任务管理。
  * [UserJot](https://userjot.com) - 提供在线聊天、反馈看板、路线图和变更日志，确保客户说的每句话都能传达给构建产品的团队和智能体。免费计划：不限发帖数、不限用户数、3 种管理员角色、2 个反馈看板、路线图、变更日志。
  * [Wikifactory](https://wikifactory.com/) - 产品设计服务，包含项目、版本控制与问题追踪。免费计划提供不限项目和协作者，以及 3GB 存储。
  * [Yodiz](https://www.yodiz.com/) - 敏捷开发与问题追踪。最多 3 名用户免费，项目数量不限。
  * [YouTrack](https://www.jetbrains.com/youtrack/buy/#edition=incloud) - 面向开源项目和私人项目的免费托管 YouTrack（InCloud）（三名用户免费）。包含时间跟踪和敏捷看板
  * [zenhub.com](https://www.zenhub.com) - 唯一内置于 GitHub 中的项目管理解决方案。公共仓库、开源项目和非营利组织免费
  * [zenkit.com](https://zenkit.com) - 项目管理与协作工具。最多 5 名成员免费，提供 5 GB 附件。
  * [Zube](https://zube.io) - 项目管理，免费计划支持 4 个项目和 4 名用户。提供 GitHub 集成。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="storage-and-media-processing"></a>
## 存储与媒体处理

  * [AndroidFileHost](https://androidfilehost.com/) - 免费文件共享平台，速度、带宽、文件数量、下载次数等均不限。主要面向 Android 开发相关文件，如 APK 构建、自定义 ROM 与修改等。但似乎也接受其他任意文件。
  * [anon.li Drop](https://anon.li/drop) - 零知识端到端加密（E2EE）文件共享，采用客户端 AES-256-GCM 加密，服务器端零数据访问。通过网站、CLI 或 API 可免费上传最多 5GB 的文件，最长有效期为 3 天。
  * [borgbase.com](https://www.borgbase.com/) - 为 Borg Backup 提供简单安全的异地备份托管。提供 10 GB 免费备份空间和两个存储库。
  * [cloudinary.com](https://cloudinary.com/) - 面向网站和应用的图片上传、强大处理、存储与交付，提供 Ruby、Python、Java、PHP、Objective-C 等更多语言库。免费层包含每月 25 个额度。一个额度等于 1,000 次图片处理、1 GB 存储或 1 GB CDN 用量。
  * [degoo.com](https://degoo.com/) - 基于 AI 的云存储，免费提供最多 20 GB、三台设备，以及 5 GB 推荐奖励（账户闲置 90 天后失效）。
  * [dlvr.sh](https://dlvr.sh/) - 面向智能体和自动化的临时文件投递。免费层每 24 小时包含 10 次投递，可通过 API、MCP 和 CLI 访问。
  * [Dropshare](https://dropsha.re) - 零知识文件共享。端到端加密文件共享，采用 AES-256-GCM 加密、客户端处理和服务器端零数据访问。可免费上传最多 1GB 的文件，不收集任何数据。
  * [embed.ly](https://embed.ly/) - 提供用于在网页中嵌入媒体、响应式图片缩放和从网页提取元素的 API。每月最多 5,000 个 URL，每秒 15 次请求，免费
  * [Ente](https://ente.io/) - Ente 是一个端到端加密的云端服务，用于存储照片、视频和 2FA 密钥。也可自行托管，并提供慷慨的 10GB 永久免费层。对于免费层用户，仅保留单份数据副本。
  * [file.cafe](https://file.cafe/) - 无需账户即可免费上传每个最大 20 GB 的文件；文件在 7 天后删除，或使用免费账户时为 30 天。提供用于从终端或 CI 上传的开源 CLI。
  * [FileShot.io](https://fileshot.io) - 零知识加密文件共享。AES-256-GCM 浏览器端加密确保文件在上传前已在浏览器中加密。发送方和接收方均无需账户。可自行托管（MIT 开源）。免费层提供不限上传次数且无文件大小限制。
  * [file.io](https://www.file.io) - 提供 2 GB 文件存储。文件在下载一次后自动删除。提供与存储交互的 REST API。限速为每分钟一次请求。
  * [freetools.site](https://freetools.site/) - 免费在线工具。转换或编辑文档、图片、音频、视频等。
  * [getpantry.cloud](https://getpantry.cloud/) - 一个简单的 JSON 数据存储 API，非常适合个人项目、黑客松和移动应用！
  * [GoFile.io](https://gofile.io/) - 免费文件共享与存储平台，可通过 Web 界面和 API 使用。文件大小、带宽、下载次数等不限。但文件在处于非活跃状态（超过十天没有下载）时会被删除。
  * [gumlet.com](https://www.gumlet.com/) - 通过 CDN 提供图片和视频托管、处理和流媒体传输。提供慷慨的免费层：视频每月 250 GB，图片每月 30 GB。
  * [icedrive.net](https://www.icedrive.net/) - 简单的云存储服务。提供 10 GB 免费存储
  * [image-charts.com](https://www.image-charts.com/) - 不限图片图表生成，带水印
  * [ImageEngine](https://imageengine.io/) - ImageEngine 是一个易用的全球图片 CDN。60 秒内完成设置。支持 AVIF 和 JPEGXL，以及 WordPress、Magento、React、Vue 等插件。可在[此处](https://imageengine.io/developer-program/)领取免费开发者账户。
  * [imagekit.io](https://imagekit.io) - 图片 CDN，提供自动优化、实时处理和存储，可在几分钟内集成到现有设置中。免费计划包含每月最多 20GB 带宽。
  * [ImgBB](https://imgbb.com/) - ImgBB 是一个不限图片托管服务。将图片拖放到屏幕任意位置。每张图片限制 32 MB。上传图片后可获得直接图片链接、BBCode 和 HTML 缩略图。登录可查看上传历史。
  * [Imgbot](https://github.com/marketplace/imgbot) - Imgbot 是一个友好的机器人，可优化图片并节省时间。优化后的图片文件更小，且不损失质量。开源项目免费使用。
  * [imgen](https://www.jitbit.com/imgen/) - 即时图片生成 API（背景上的文字、logo），用于 opengraph 图片，免费、无水印、带 CDN
  * [imgix](https://www.imgix.com/) - 图片缓存、管理与 CDN。免费计划包含 1000 张源图、无限处理和 100 GB 带宽
  * [imgduck.com](https://imgduck.com/) - 极简且快速的图片托管服务，支持直接链接和 API。免费层提供 1GB 存储和每月不限请求次数
  * [internxt.com](https://internxt.com) - Internxt Drive 是基于绝对隐私和毫不妥协安全性的零知识文件存储服务。注册即免费获得 10 GB，永久有效！
  * [kraken.io](https://kraken.io/) - 面向网站性能的图片优化即服务，免费计划支持最大 1 MB 的文件
  * [LibreQR](https://libreqr.com) - 注重隐私且无跟踪的免费二维码生成器。免费使用，不收集任何数据。
  * [MConverter](https://mconverter.eu/) - 批量转换文件。支持多种格式，包括 [AVIF](https://mconverter.eu/convert/to/avif/) 和 JXL。可从视频提取图像帧。可压缩 PDF。每 24 小时免费处理 15 个文件，每个最大 100 MB，以八个一批处理。
  * [nitropack.io](https://nitropack.io/) - 通过完整的前端优化（缓存、图片和代码优化、CDN）在自动模式下加速网站。每月最多 5,000 次页面浏览量免费
  * [npoint.io](https://www.npoint.io/) - 支持协作式 schema 编辑的 JSON 存储
  * [MantleDB](https://mantledb.sh) - 面向脚本和小型应用的匿名 JSON 存储。无需注册；使用 Master AID 进行更新，使用只读 RID 进行公共读取。免费层包含 1 个存储桶（限制 1MB），并采用 72 小时不活跃的清理策略。
  * [We.Team](https://www.we.team/en) - 从一个地方加密、共享、复制和移动所有云存储文件。基础计划提供不限文件传输，单个文件最大 250 MB，并允许五个加密文件
  * [packagecloud.io](https://packagecloud.io/) - 面向 YUM、APT、RubyGem 和 PyPI 的托管软件包仓库。提供有限的免费计划和开源计划，可按需申请
  * [pcloud.com](https://www.pcloud.com/) - 云存储服务。最多 10 GB 免费存储
  * [Pinata IPFS](https://pinata.cloud) - Pinata 是在 IPFS 上上传和管理文件的最简单方式。我们友好的用户界面和 IPFS API 使 Pinata 成为平台、创作者和收藏家最易用的 IPFS pinning 服务。免费提供 1 GB 存储，以及 API 访问权限。
  * [plot.ly](https://plot.ly/) - 图表绘制与数据分享。免费版包含无限公开文件和十个私有文件
  * [podio.com](https://podio.com/) - 你可以与最多五人的团队一起使用 Podio，并试用 Basic Plan 的功能（用户管理除外）
  * [Proton Drive](https://proton.me/drive) - 用于文件和重要文档的超安全云存储。免费版提供 5gb 的存储空间。
  * [QRdx](https://qrdx.dev) - 免费开源的二维码生成器，另附无需密钥的图片 API（SVG、PNG、WebP 或 EPS）。免费：无需账户即可生成无限静态二维码，图片 API 每分钟最多 300 次请求，免费账户可创建 10 个带扫描分析的动态二维码。
  * [QRtracer](https://qrtracer.io) - 免费二维码生成器，内置扫描分析、批量生成与品牌定制，专注可靠性且完全无广告。
  * [QuickChart](https://quickchart.io) - 生成可嵌入的图片图表、图形和二维码
  * [redbooth.com](https://redbooth.com) - P2P 文件同步，最多 2 位用户免费
  * [resmush.it](https://resmush.it) - reSmush.it 是一项免费的图片优化 API。reSmush.it 已被集成到 WordPress、Drupal、Magento 等最常见的 CMS 中。reSmush.it 是使用最广泛的图片优化 API，已处理超过七十亿张图片，且仍然免费。
  * [sirv.com](https://sirv.com/) - 智能图片 CDN，支持即时图片优化和调整大小。免费版包含 500 MB 存储和 2 GB 带宽。
  * [SlingSite](https://slingsite.github.io) - 批量创建图片和视频的所有优化版本。完全免费。对于每张图片，你会得到以下格式：在三种所选分辨率（桌面、平板、移动）下的 AVIF、WEBP 和 JPG。对于视频，你会得到：WebM（VP9 编码）、MP4（HEVC 编码，即 H.265）和 MP4（AVC 编码，即 H.264），外加以首帧生成的封面图。
  * [sync.com](https://www.sync.com/) - 端到端加密的云存储服务。5 GB 免费存储
  * [Tigris](https://www.tigrisdata.com/) - 无出口费用的 S3 兼容对象存储。免费版包含每月 5 GB 存储、10,000 次写请求和 100,000 次读请求，无需绑卡。
  * [tinypng.com](https://tinypng.com/) - 用于压缩和调整 PNG 与 JPEG 图片大小的 API，每月免费提供 500 次压缩
  * [transloadit.com](https://transloadit.com/) - 处理文件上传以及视频、音频、图片、文档的编码。通过 GitHub Student Developer Pack，开源项目、慈善机构和学生可免费使用。商业应用可获得 2 GB 免费额度用于试用
  * [twicpics.com](https://www.twicpics.com) - 响应式图片即服务。它提供图片 CDN、媒体处理 API 和前端库，以自动完成图片优化。该服务在每月 3GB 流量以内免费。
  * [uploadcare.com](https://uploadcare.com/hub/developers/) - Uploadcare 基于前沿算法，提供具备终极工具集的媒体流水线。所有功能对开发者完全免费：文件上传 API 与 UI、图片 CDN 与源站服务、自适应分发以及智能压缩。免费版包含 3000 次上传、3 GB 流量和 3 GB 存储。
  * [VaocherApp QR Code Generator](https://www.vaocherapp.com/qr-code-generator) - 轻松为礼品卡、代金券和促销活动创建自定义二维码。支持自定义样式、颜色、Logo 等

**[⬆️ 返回顶部](#table-of-contents)**

<a id="design-and-ui"></a>
## 设计与 UI

  * [Beste](https://beste.co) - 基于 shadcn/ui 区块的组合优先网站构建器。免费版允许你绑定自己的自定义域名，并包含无限页面、多语言支持、博客、表单和托管。
  * [BoxySVG](https://boxy-svg.com) - 一款免费的、可安装的 Web 应用，用于绘制 SVG 并导出为 SVG、PNG、jpeg 等格式。
  * [BrandIcons](https://brandicons.dev) - 网站图标（Favicon）API。基于 AI 的发现能力，可为没有图标甚至没有 Web 服务器的域名提供图标。免费版包含每月 500,000 次请求（需署名）。
  * [Calendar Icons Generator](https://calendariconsgenerator.app/) - 一键生成整整一年的独特图标，完全免费
  * [Canva](https://canva.com) - 用于创建视觉内容的免费在线设计工具。
  * [CodedThemes](https://codedthemes.com/) - 提供精心打造的管理后台和 UI 组件包，旨在简化并加速现代 Web 开发。
  * [Excalidraw](https://excalidraw.com/) - 一款免费的在线绘图文档网页，支持免费保存到本地和导出。
  * [figma.com](https://www.figma.com) - 面向团队的在线协作设计工具；免费版包含无限文件和查看者，最多 2 位编辑者和三个项目。
  * [Flows](https://flows.sh/) - 一个高度可定制的产品采用平台，用于构建新手引导和用户互动体验。最多 250 名月度追踪用户可免费使用。
  * [JoyDemo](https://joydemo.com) - 为你的网站或应用创建交互式、可点击的演示。免费提供无限演示和无限浏览量。
  * [lensdump.com](https://lensdump.com/) - 免费的云端图片托管。
  * [Logo.dev](https://www.logo.dev) - 覆盖 44M+品牌的 Logo API，使用起来就像调用一个 URL 一样简单。前 10,000 次 API 调用免费。
  * [logoapi.sh](https://logoapi.sh/) - 无需密钥或注册的 Logo API，是理想的 Clearbit Logo API 替代方案，可为任何域名提供 SVG Logo。每个站点每月 2M 次免费请求。
  * [marvelapp.com](https://marvelapp.com/) - 设计、原型与协作工具，免费版仅限一位用户和一个项目。
  * [Mindmup.com](https://www.mindmup.com/) - 免费无限思维导图，并存储在云端。你的思维导图可随时随地、即时地从任何设备访问。
  * [Mockplus iDoc](https://www.mockplus.com/idoc) - Mockplus iDoc 是一款强大的设计协作与交付工具。免费版包含三位用户和五个项目，且所有功能均可用。
  * [photopea.com](https://www.photopea.com) - 一款免费、先进的在线设计编辑器，拥有 Adobe Photoshop 风格的界面，支持 PSD、XCF 和 Sketch 格式（Adobe Photoshop、Gimp 和 Sketch App）。
  * [Plasmic](https://www.plasmic.app/) - 一款快速、易用、强大的网页设计工具和页面构建器，可集成到你的代码库中。构建响应式页面或复杂组件；可选地用代码扩展；并发布到生产站点和应用。
  * [Proto.io](https://www.proto.io) - 无需编码即可创建完全交互式的 UI 原型。免费版在免费试用结束后可用。免费版包含一位用户、一个项目、五个原型、100MB 在线存储以及 proto.io 应用的预览。
  * [Quant Ux](https://quant-ux.com/) - Quant Ux 是一款原型与设计工具。它完全免费，同时也是开源的。
  * [Shadcn Studio](https://shadcnstudio.com/theme-editor) - 在不同组件和布局中预览你的主题更改。
  * [Canva](https://www.canva.com/mockups/) - 创建产品样机，200 个免费样机。
  * [SVGicons.com](https://svgicons.com/) - 面向 312K+ 开源 SVG 图标的免费搜索引擎，提供开箱即用的 SVG、React、Vue、HTML 和 CSS 代码。
  * [TeleportHQ](https://teleporthq.io/) - 低代码前端设计与开发平台。TeleportHQ 是协作式前端平台，可即时创建并发布无头静态网站。三个免费项目、无限协作者和免费的代码导出。
  * [Umso](https://www.umso.com/) - 无需代码即可为你的初创公司生成、编辑和发布精美的网站和落地页。免费版涵盖一个站点，包含主页、博客和免费子域名，并带有 Umso 品牌标识。
  * [Unicorn Platform](https://unicornplatform.com/) - 省心的落地页构建器，含托管服务。可免费创建一个网站。
  * [Updrafts.app](https://updrafts.app) - 面向基于 tailwindcss 设计的可视化网站构建器。非商业用途免费。
  * [Webflow](https://webflow.com) - 带动画和网站托管的可视化网站构建器。两个项目免费。
  * [Webstudio](https://webstudio.is/) - Webflow 的开源替代品。免费版在其域名上提供无限网站。支持五个绑定自定义域名的网站。每月一万个页面浏览量。2 GB 资源存储。
  * [whimsical.com](https://whimsical.com/) - 协作式流程图、线框图、便签和思维导图。最多可创建 4 个免费看板。
  * [Zeplin](https://zeplin.io/) - 设计师与开发者协作平台。展示设计、资源和样式指南。一个项目免费。
  * [WrapPixel](https://www.wrappixel.com/) - 下载使用 Angular、React、VueJs、NextJS 和 NuxtJS 打造的高品质免费和付费管理后台模板！HTML 主题和 UI 组件包助你更快地创建应用！
  * [Themeselection](https://themeselection.com/) - 精选高品质、现代设计、专业且易用的免费管理后台模板，
  * [AdminMart](https://adminmart.com/) - 使用 Angular、Bootstrap、React、VueJs、NextJS 和 NuxtJS 打造的高品质免费和付费管理后台与网站模板！

**[⬆️ 返回顶部](#table-of-contents)**

<a id="data-visualization-on-maps"></a>
## 地图数据可视化

  * [Clockwork Micro](https://clockworkmicro.com/) - 如钟表般精准的地图工具。每月五万次免费查询（地图切片、db2vector、海拔）。
  * [Foursquare](https://developer.foursquare.com/) - 通过 Places API 和 Pilgrim SDK 提供的位置发现、场所搜索和上下文感知内容。
  * [geoapify.com](https://www.geoapify.com/) - 矢量与栅格地图切片、地理编码、地点、路径规划、等时线 API。每天三千次免费请求。
  * [geocod.io](https://www.geocod.io/) - 通过 API 或 CSV 上传进行地理编码。每天两千五百次免费查询。
  * [geocodify.com](https://geocodify.com/) - 通过 API 或 CSV 上传进行地理编码与地理解析。每月 10k 次免费查询。
  * [geojs.io](https://www.geojs.io/) - 高可用性的 REST/JSON/JSONP IP 地理位置查询 API。
  * [Geokeo api](https://geokeo.com) - 带语言纠正等功能的地理编码 API。全球覆盖。每天 2,500 次免费查询
  * [graphhopper.com](https://www.graphhopper.com/) - 为路径规划、路线优化、距离矩阵、地理编码和地图匹配提供免费的开发者套餐。
  * [here](https://developer.here.com/) - 面向地图和位置感知应用的 API 和 SDK。每月 250k 笔交易免费。
  * [IP Geolocation](https://ipgeolocation.io/) - 提供 30K 请求/月的免费开发者套餐。
  * [ipstack](https://ipstack.com/) - 通过 IP 地址定位并识别网站访客
  * [LatLng](https://www.latlng.work) - 地理编码、逆地理编码、地点、静态地图和矢量地图切片 API。免费版包含每天 3,000 次地理编码请求、每天 300 次逆地理编码请求和每天 100 张静态地图图片。
  * [locationiq.com](https://locationiq.com/) - 地理编码、地图和路径规划 API。每天五千次请求免费。
  * [mapbox.com](https://www.mapbox.com/) - 用于展示地图数据的地图、地理空间服务和 SDK。
  * [maps.stamen.com](https://maps.stamen.com/) - 免费地图切片和切片托管。
  * [maptiler.com](https://www.maptiler.com/cloud/) - 用于地图可视化的矢量地图、地图服务和 SDK。免费矢量切片每周更新，提供四种地图样式。
  * [nominatim.org](https://nominatim.org/) - OpenStreetMap 的免费地理编码服务，提供全球地址搜索功能和逆地理编码能力。
  * [opencagedata.com](https://opencagedata.com) - 汇聚 OpenStreetMap 及其他开放地理数据源的地理编码 API。每天两千五百次免费查询。
  * [opengeocoding.com](https://opengeocoding.com) - 用 Rust 编写的源码可得地理编码器：在开放数据上进行地址搜索、自动补全和逆地理编码。可自行托管或使用托管 API。每月五万次免费查询。
  * [osmnames](https://osmnames.org/) - 地理编码，搜索结果按相关 Wikipedia 页面的热度排序。
  * [positionstack](https://positionstack.com/) - 面向全球地点和坐标的免费地理编码。个人使用每月 25,000 次请求。
  * [stadiamaps.com](https://stadiamaps.com/) - 地图切片、路径规划、导航及其他地理空间 API。非商业用途和测试每月 200,000 免费额度。
  * [SqlInt](https://sqlint.com) — 浏览器内 SQL 工作区，包含 JOIN 可视化工具、SQL 格式化器、CSV/JSON 转 SQL 转换器以及练习题等免费工具，无需账户或信用卡。
  * [WayMatrix](https://www.waymatrix.io) - 为北美提供出行时长与距离矩阵、路线指引和等时线 API。免费版每月涵盖 25,000 个元素，无需绑卡。
  * [waymorphic.com](https://waymorphic.com/) - 矢量地图切片（OpenMapTiles 架构）、MapLibre 样式、地理编码与逆地理编码 API。无需 API 密钥、无请求限制，遵循合理使用政策。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="package-build-system"></a>
## 软件包构建系统

  * [build.opensuse.org](https://build.opensuse.org/) - 面向多种发行版（SUSE、EL、Fedora、Debian 等）的软件包构建服务。
  * [copr.fedorainfracloud.org](https://copr.fedorainfracloud.org) - 基于 Mock 的 RPM 构建服务，面向 Fedora 和 EL。
  * [help.launchpad.net](https://help.launchpad.net/Packaging) - Ubuntu 和 Debian 的构建服务。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="ide-and-code-editing"></a>
## IDE 与代码编辑


  * [Android Studio](https://developer.android.com/studio) - Android Studio 提供最快的工具，用于在各类 Android 设备上构建应用。开源 IDE 对所有人免费，是最佳的 Android 应用开发环境。支持 Windows、Mac、Linux，甚至 ChromeOS！
  * [Apache Netbeans](https://netbeans.apache.org/) - 开发环境、工具平台和应用框架。
  * [apiary.io](https://apiary.io/) - 协作式 API 设计工具，具备即时 API 模拟和自动生成的文档（免费提供无限 API 蓝图，用一个管理员账户即可支持无限用户，并含托管文档）。
  * [BBEdit](https://www.barebones.com/) - BBEdit 是一款流行且可扩展的 macOS 编辑器。免费模式提供[强大的核心功能集](https://www.barebones.com/products/bbedit/comparison.html)以及升级到高级功能的路径。
  * [Binder](https://mybinder.org/) - 将 Git 仓库转换为一组交互式笔记本。这是一项免费的公共服务。
  * [BlueJ](https://bluej.org) - 一款面向初学者的免费 Java 开发环境，已被全球数百万人使用。由 Oracle 提供支持，简洁的 GUI 助力初学者上手。
  * [Brackets](https://brackets.io/) - Brackets 是一款专为 Web 开发设计的开源文本编辑器。它轻量、易用且高度可定制。
  * [cacher.io](https://www.cacher.io) - 带标签的代码片段整理器，支持 100 多种编程语言。
  * [cocalc.ai](https://cocalc.ai/) - 云端协同计算。通过浏览器访问完整的 Ubuntu，内置协作功能，并预装大量用于数学、科学、数据科学的免费软件：Python、LaTeX、Jupyter Notebooks、SageMath、scikitlearn 等。
  * [Code::Blocks](https://codeblocks.org) - 免费的 Fortran 与 C/C++ IDE。开源，可在 Windows、macOS 和 Linux 上运行。
  * [Codeground](https://codeground.ai/) - 免费的浏览器 IDE 和在线练习场，支持 15+ 语言以及 Postgres、MySQL、MongoDB 和 Redis。提供可分享的代码片段、编程面试和云端工作区。免费练习场无需安装。
  * [codiga.io](https://codiga.io/) - 编码助手，让你可以直接在 IDE 中搜索、定义和复用代码片段。对个人和小型组织免费。
  * [Components.studio](https://webcomponents.dev/) - 在隔离环境中编写代码组件，以故事形式进行可视化，测试它们，并发布到 npm。
  * [Eclipse Che](https://www.eclipse.dev/che/) - 面向开发者团队的基于 Web 且 Kubernetes 原生的 IDE，支持多语言。开源并由社区驱动。由 Red Hat 托管的在线实例可在 [workspaces.openshift.com](https://workspaces.openshift.com/) 访问。
  * [ForgeCode](https://forgecode.dev/) - 面向 Claude、GPT4 系列、Grok、Deepseek、Gemini 及所有前沿模型的 AI 结对编程工具。原生适配你的 CLI，并可与任何 IDE 无缝集成。免费版包含基础 AI 模型访问和本地处理。
  * [GetVM](https://getvm.io) - Chrome 侧边栏中的即时免费 Linux 和 IDE。免费版包含每天 5 个 VM。
  * [JDoodle](https://www.jdoodle.com) - 支持 60 多种编程语言的在线编译器和编辑器，免费版可通过 REST API 编译代码，每天最多 200 个额度。
  * [jetbrains.com](https://jetbrains.com/products.html) - 生产力工具、IDE 和部署工具（即 [IntelliJ IDEA](https://www.jetbrains.com/idea/)、[PyCharm](https://www.jetbrains.com/pycharm/) 等）。为学生、教师、开源项目和用户组提供免费许可。
  * [JSONPlaceholder](https://jsonplaceholder.typicode.com/) - 一些以 JSON 格式返回假数据的 REST API 端点。如果你想本地运行服务器，源代码同样可得。
  * [Lazarus](https://www.lazarus-ide.org/) - Lazarus 是一款与 Delphi 兼容的跨平台 IDE，用于快速应用开发。
  * [LiveCodes](https://livecodes.io) - 一款开源的客户端代码练习场，支持 90+ 语言/框架。项目可保存、导出、分享、同步、部署（到 GitHub Pages）并嵌入网页。对移动端友好。可自行托管。无限使用免费。无需账户。
  * [MarsCode](https://www.marscode.com/) - 一款免费的 AI 驱动云端 IDE。
  * [micro-jaymock](https://micro-jaymock.now.sh/) - 用于生成假 JSON 数据的微型 API 模拟微服务。
  * [mockaroo](https://mockaroo.com/) - Mockaroo 让你能以 CSV、JSON、SQL 和 Excel 格式生成逼真的测试数据。你还可以为后端 API 创建模拟。
  * [Mocklets](https://mocklets.com) - 一款基于 HTTP 的模拟 API 模拟器，有助于模拟 API 以实现更快的并行开发和更全面的测试，提供终身免费版。
  * [OneCompiler](https://onecompiler.com/) - 免费在线编译器，支持 70+ 语言，包括 Java、Python、C++、JavaScript。
  * [OnlineCompiler.io](https://onlinecompiler.io/) - 支持 46 种语言的在线编译器和代码执行 API。编辑器免费且无需登录，免费 API 套餐包含每月 100,000 次运行。
  * [OnlineGDB](https://onlinegdb.com) - 一款免费的在线 IDE，支持 40+ 语言，预装了大量库；还带有调试选项、编译标志、教程和一个问答页面！
  * [pterocos](https://pterocos.eu.org) - 面向前端开发者的免费开源浏览器端编码环境。使用 VS Code 级别的编辑器（monaco）编写 HTML、CSS 和 JS，支持实时预览、scss/typeScript/babel，以及用于调试和建议的 AI 聊天助手。所有项目保存到本地存储。永久免费——无需账户。
  * [Paiza](https://paiza.cloud/en/) - 无需任何配置即可在浏览器中开发 Web 应用。免费版提供一台服务器，终身 24 小时，每天 4 小时运行时长，配备 2 个 CPU 核心、2 GB 内存和 1 GB 存储。
  * [PHPSandbox](https://phpsandbox.io/) - 在线 PHP 开发环境
  * [Replit](https://replit.com/) - 支持多种编程语言的云端编码环境。
  * [RunMat](https://runmat.com/sandbox) - 浏览器中的 GPU 加速数值计算 IDE。编写并运行 MATLAB 语法的 .m 文件，通过 WebAssembly 和 WebGPU 自动进行 GPU 加速。无需安装、无需账户、无许可费用。开源运行时，支持 CLI、NPM 包和 Jupyter 内核。
  * [SoloLearn](https://code.sololearn.com) - 一款非常适合运行代码片段的云端编程练习场。支持多种编程语言。运行代码无需注册，但在其平台保存代码时则需要注册。还为初学者和中级编程者提供免费课程。
  * [stackblitz.com](https://stackblitz.com/) - 用于创建、编辑和部署全栈应用的在线/云端代码 IDE。支持任何流行的基于 NodeJs 的前端和后端框架。创建新项目的短链：[https://node.new](https://node.new)。
  * [Sublime Text](https://www.sublimetext.com/) - Sublime Text 是一款流行、多用途且高度可定制的文本编辑器，用于编码和文本编辑任务。
  * [Visual Studio Code](https://code.visualstudio.com/) - 重新定义并针对构建和调试现代 Web 与云应用进行优化的代码编辑器。由微软开发。
  * [Visual Studio Community](https://visualstudio.microsoft.com/vs/community/) - 功能齐全的 IDE，拥有数千个扩展，支持跨平台应用开发（可下载适用于 iOS 和 Android 的 Microsoft 扩展）、桌面、Web 和云开发，支持多语言（C#、C++、JavaScript、Python、PHP 等）。
  * [VSCodium](https://vscodium.com/) - 由社区驱动、无遥测/追踪、采用自由许可分发的微软编辑器 VSCode 二进制版本
  * [wakatime.com](https://wakatime.com/) - 通过文本编辑器插件量化你的编码活动指标，提供有限的免费套餐。
  * [Wave Terminal](https://waveterm.dev/) - Wave 是一款开源、跨平台的终端，用于无缝工作流。可内联渲染任何内容。保存会话和历史记录。基于开放的 Web 标准。支持 MacOS 和 Linux。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="analytics-events-and-statistics"></a>
## 分析、事件与统计

  * [amplitude.com](https://amplitude.com/) - 每月 1 百万个事件，最多 2 个应用
  * [AppFit](https://appfit.io) - AppFit 是一款全面的分析和产品管理工具，旨在实现对分析和产品更新的无缝跨平台管理。免费版包含每月 10,000 个事件、产品日志和每周洞察。
  * [Aptabase](https://aptabase.com) - 面向移动和桌面应用的开源、注重隐私且简洁的分析工具。提供适用于 Swift、Kotlin、React Native、Flutter、Electron 等众多平台的 SDK。每月最多 20,000 个事件免费。
  * [Avo](https://avo.app/) - 简化的分析发布工作流。单一可信源追踪方案、类型安全的分析追踪库、应用内调试器，以及数据可观测性，以便在发布前捕获所有数据问题。对两名工作区成员免费，并含 1 小时的数据可观测性回溯。
  * [Beampipe.io](https://beampipe.io) - Beampipe 是简洁、注重隐私的网站分析。最多 5 个域名和每月 10k 次页面浏览量免费。
  * [Cabin](https://withcabin.com) - 隐私优先、无 Cookie 的网站分析，提供逐页碳排估算和面向 AI 助手的 MCP 服务器。免费版：1 个站点，每月 10k 次页面浏览量。
  * [Clicky](https://clicky.com) - 网站分析平台。免费版面向一个网站，提供 3000 次浏览的分析。
  * [counter.dev](https://counter.dev) - 简单因此也注重隐私的网站分析。免费，或按你意愿捐赠付费。
  * [Datasense](https://usedatasense.com/) - 带有 JavaScript 错误追踪、目标和收入归因的网站分析。免费版：1 个站点，每月 5,000 个事件。
  * [DevDome](https://devdome.com) - 面向 WordPress 的无 Cookie 网站分析，可将真实访客与机器人和 AI 爬虫分开统计。免费版：无限站点、每月 50,000 次真人页面浏览量、90 天数据留存。
  * [DocBeacon](https://docbeacon.io) - 带文档追踪和互动分析的安全文档共享。免费版支持最多 20 份 PDF 文档（单份最大 10 MB）、10 位联系人和每份文档 2 次分享，并提供针对浏览、下载、时长和互动的基础分析。
  * [Dwh.dev](https://dwh.dev) - 数据云可观测性解决方案（Snowflake）。个人使用免费。
  * [Expensify](https://www.expensify.com/) - 费用报销，免费的个人报销审批工作流
  * [Fivetran](https://www.fivetran.com/) - 逆向 ETL 与运营分析平台。将数据仓库中的 10 个字段同步到 Salesforce、Zendesk、Amplitude 等 60+ SaaS。
  * [getinsights.io](https://getinsights.io) - 注重隐私、无 Cookie 的分析工具，每月最多 3k 个事件免费。
  * [Gizmo Analytics](https://gizmoanalytics.io/) - 面向管理大量站点人群的简洁分析工具。可手动安装，或让 Claude/Cursor 代为安装。每月最多 10k 个事件免费。
  * [GoatCounter](https://www.goatcounter.com/) - GoatCounter 是一个开源网站分析平台，可作为托管服务（非商业用途免费）或自托管应用使用。它旨在提供易用、有意义且注重隐私的网站分析，作为 Google Analytics 或 Matomo 的替代方案。免费版面向非商业用途，包含无限站点、六个月数据留存和每月 100k 次页面浏览量。
  * [Google Analytics](https://analytics.google.com/) - Google Analytics
  * [heap.io](https://heap.io) - 自动捕获 iOS 或 Web 应用中的每个用户操作。每月最多 10K 个会话免费。
  * [Hightouch](https://hightouch.com/) - Hightouch 是一个逆向 ETL 平台，帮助你将客户数据从数据仓库同步到 CRM、营销和支持工具。免费版提供一个可供同步的目的地。
  * [HitKeep](https://hitkeep.com/) - 注重隐私、开源的网站和产品分析平台，提供免费云套餐，包含 3 个网站、3 名团队成员、60 天数据留存、AI 分析、目标、漏斗、事件和命中。
  * [Hotjar](https://contentsquare.com/) - 网站分析与报告。免费版允许每天 2000 次页面浏览量。每天一百张快照（最大容量 300）。三张快照热力图可保存 365 天。团队成员无限。还在应用内和独立调查中提供带截图的反馈小组件。免费版允许创建 3 个调查和 3 个反馈小组件，并每月收集 20 条响应。
  * [Lyssna](https://www.lyssna.com/) - 在真实用户身上测试设计和原型，并追踪访客。免费版包含无限快速研究、三个席位和 15 份自主招募的测试或调查响应。
  * [Mixpanel](https://mixpanel.com/) - 每月 100,000 名追踪用户，无限数据历史和席位，可选择美国或欧盟数据驻留
  * [Moesif](https://www.moesif.com) - 面向 REST 和 GraphQL 的 API 分析。（每月最多 500,000 次 API 调用免费）
  * [PostHog](https://posthog.com) - 完整的产品分析套件，每月最多 1 百万个追踪事件免费。还提供每月 250 次响应的无限应用内调查。
  * [Pug](https://pug.sh) - 开源产品分析，具备自动采集、趋势、漏斗、留存、用户流和统一用户画像。免费版包含每月 100,000 个事件和 1 年数据留存。
  * [Repohistory](https://repohistory.com) - 用于追踪 GitHub 仓库超过 14 天流量历史的精美仪表盘。免费版允许用户监控单个仓库的流量。
  * [Row Zero](https://rowzero.com) - 极速的互联电子表格。可直接连接数据数据库、S3 和 API。即时导入、分析、绘图并共享数百万行数据。三个永久免费的工作簿。
  * [RudderStack](https://rudderstack.com/) - 将事件流式传输到 200+ 目的地和数据仓库，并支持逆向 ETL。附带面向 AI 智能体的 MCP 服务器和 CLI。每月 250k 个事件永久免费。
  * [Rybbit](https://rybbit.io) - 开源、无 Cookie 的 Google Analytics 替代品，直观程度高出 10 倍。免费版每月有 3,000 个事件。
  * [Seline](https://seline.so) - Seline 是一款简洁且注重隐私的网站和产品分析工具。无 Cookie、轻量、独立。免费版包含每月 3,000 个事件，并可使用我们所有功能，例如仪表盘、用户旅程、漏斗等。
  * [Spreelytics](https://spreelytics.com) - 隐私优先的网站和产品分析 SaaS，可追溯你的收入来源。免费版：每月 1 百万个事件、无限项目和团队成员，包含大部分所需功能，如仪表盘、目标、漏斗、AI 爬虫、收入等。
  * [StatCounter](https://statcounter.com/) - 网站访客分析。免费版可分析最近 500 位访客。
  * [Stats4U](https://www.stats4u.net/) - 自 2006 年起由波兰运营的访客计数器和网站统计服务。网站所有者选择一种计数器样式，复制代码并粘贴到自己的站点即可；无需账户。免费，无付费套餐。隐私优先：Stats4U 不设置 Cookie，计数器数据在运营商位于欧盟的自有服务器上处理。
  * [Statsig](https://statsig.com) - 涵盖分析、功能开关和 A/B 测试的一体化平台。每月最多 1 百万个计量事件免费。
  * [TraceLog](https://tracelog.io/) - 面向电商的 AI 分析。用自然语言就你的分析提问，获得可执行的建议，并借助 AI 驱动的洞察提升收入。每月最多 10k 个事件免费。
  * [Trackingplan](https://www.trackingplan.com/) - 自动检测数字分析、营销数据和像素问题，维护最新的追踪方案，并促进无缝协作。可将其部署到生产环境并使用真实流量，或在无需编写代码的情况下为回归测试增加分析覆盖。
  * [TrackWith Dicloud](https://dicloud.net/trackwith-privacy-focused-analytics/) - 免费轻量、注重隐私的 Google Analytics 替代品。无限页面浏览量、无限访客、无限页面热力图和目标追踪。最多 3 个域名和每个域名 600 次会话回放免费。
  * [Umami](https://umami.is/) - 简洁、快速、注重隐私的开源 Google Analytics 替代品。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="visitor-session-recording"></a>
## 访客会话录制

  * [FullStory.com](https://www.fullstory.com) - 每月 1,000 个会话，数据保留一个月，三个用户席位。更多信息见[此处](https://help.fullstory.com/hc/en-us/articles/360020623354-FullStory-Free-Edition)。
  * [howuku.com](https://howuku.com) - 追踪用户交互、参与度和事件。每月最多 5,000 次访问免费
  * [inspectlet.com](https://www.inspectlet.com/) - 单个网站每月 2,500 个会话免费
  * [LogRocket.com](https://www.logrocket.com) - 每月 1,000 个会话，保留 30 天，含错误追踪和实时模式
  * [Microsoft Clarity](https://clarity.microsoft.com/) - 会话录制完全免费，"无流量限制"、无项目限制、无抽样
  * [mouseflow.com](https://mouseflow.com/) - 单个网站每月 500 个会话免费
  * [OpenReplay.com](https://www.openreplay.com) - 开源会话回放，带用于复现 Bug 的开发工具、用于实时支持的直播会话以及产品分析套件。每月一千个会话，可使用所有功能，保留 7 天。
  * [Reactflow.com](https://www.reactflow.com/) - 每个站点：每天 1,000 次页面浏览、三张热力图、三个小组件、免费 Bug 追踪
  * [smartlook.com](https://www.smartlook.com/) - 面向网页和移动应用的免费套餐（每月 1500 个会话），三张热力图、一个漏斗、1 个月数据历史
  * [UXtweak.com](https://www.uxtweak.com/) - 录制并观察访客如何使用你的网站或应用。小项目免费无限时长

**[⬆️ 返回顶部](#table-of-contents)**

<a id="international-mobile-number-verification-api-and-sdk"></a>
## 国际手机号码验证 API 与 SDK

  * [numverify](https://numverify.com/) - 全球电话号码验证与查询 JSON API。每月 100 次 API 请求
  * [veriphone](https://veriphone.io/) - 通过免费、快速、可靠的 JSON API 进行全球电话号码验证。每月 1000 次请求

**[⬆️ 返回顶部](#table-of-contents)**

<a id="payment-and-billing-integration"></a>
## 支付与计费集成

  * [Adapty.io](https://adapty.io/) - 面向 iOS、Android、React Native、Flutter、Unity 或 Web 应用的移动端应用内订阅集成的一站式解决方案，附带开源 SDK。月度收入最高 10k 美元免费。
  * [AllRatesToday](https://allratestoday.com) - 提供 150+ 货币的实时中间市场汇率，附官方 JavaScript、Python 和 PHP SDK。免费版包含每月 300 次 HTTPS 请求。
  * [Autumn](https://useautumn.com/) - 面向 SaaS 的计费基础设施：定价模型、权益、用量追踪和结账。免费版包含 25,000 的月度计费额、10,000 名客户和 10 百万次 API 请求。
  * [BillDog.io](https://billdog.io/)  - 应用内订阅付费墙、A/B 测试、产品分析和消息推送，附适用于 iOS、Android、React Native、Flutter、Unity 和 Web 的 SDK。追踪收入最高每月 3k 美元以及每月 1 百万次分析事件免费。
  * [Canjean](https://canjean.com/exchange-rate-api) - 面向 150+ 货币的免费汇率 API，支持 JSON、CSV 和纯文本，无需 API 密钥或注册。
  * [Churnkey](https://churnkey.co) - 面向订阅业务的取消流程（已开源）、流失指标和收入分析。永久免费。
  * [Currencyapi](https://currencyapi.com) - 免费的货币转换和汇率数据 API。每月免费 300 次请求，私人使用每分钟 10 次请求。
  * [CurrencyApi](https://currencyapi.net/) - 以 JSON 和 XML 形式提供法币和加密货币的实时汇率。免费版提供每月 1,250 次 API 请求。
  * [CurrencyFreaks](https://currencyfreaks.com/) - 提供当前和历史货币汇率。提供每月 1000 次请求的免费开发者套餐。
  * [currencylayer](https://currencylayer.com/) - 为你的业务提供可靠的汇率和货币转换，每月免费 100 次 API 请求。
  * [exchangerate-api.com](https://www.exchangerate-api.com) - 易用的货币转换 JSON API。免费版每天更新一次，限制为每月 1,500 次请求。
  * [FraudLabsPRO](https://www.fraudlabspro.com) - 帮助商家防范支付欺诈和拒付。提供每月 500 次查询的免费 Micro 套餐。
  * [FxRatesAPI](https://fxratesapi.com) - 提供实时和历史汇率。免费版需要署名。
  * [Moesif API Monetization](https://www.moesif.com/) - 通过基于用量的计费从 API 中获取收入。可连接 Stripe、Chargebee 等。免费版提供每月 30,000 个事件。
  * [ParityVend](https://www.ambeteco.com/ParityVend/) - 根据访客所在位置自动调整定价，以拓展全球业务并进入新市场（购买力平价）。免费版包含每月 7,500 次 API 请求。
  * [Qonversion](https://qonversion.io/) - 一体化跨平台订阅管理平台，提供分析、A/B 测试、Apple Search Ads、远程配置以及用于优化应用内购买和变现的增长工具。兼容 iOS、Android、React Native、Flutter、Unity、Cordova、Stripe 和 Web。月度追踪收入最高 10k 美元免费。
  * [RevenueCat](https://www.revenuecat.com/) - 应用内购买和订阅的托管后端（iOS 和 Android）。追踪收入最高每月 2.5k 美元免费。
  * [UsageRail](https://usagerail.com/) - 面向付费 API 的 API 密钥、速率限制、配额和基于用量的计费，在你自己的服务器内部校验，无需网关。每月计费额最高 1,000 美元以及每月 1 百万次请求免费。
  * [vatlayer](https://vatlayer.com/) - 即时 VAT 号码验证和欧盟 VAT 税率 API，每月免费 100 次 API 请求

**[⬆️ 返回顶部](#table-of-contents)**

<a id="docker-related"></a>
## Docker 相关

  * [Appish](https://appi.sh/) - 只需一次 docker push，即可托管 Docker 容器用于演示。免费版包含 1 个槽位，每次会话 2 小时。
  * [Container Registry Service](https://container-registry.com/) - 基于 Harbor 的容器管理解决方案。免费版为私有仓库提供 1 GB 存储。
  * [Docker Hub](https://hub.docker.com) - 一个免费私有仓库和无限公开仓库，用于构建和存储 Docker 镜像
  * [quay.io](https://quay.io/) - 构建和存储容器镜像，提供无限免费公开仓库
  * [ttl.sh](https://ttl.sh/) - 匿名且临时的 Docker 镜像仓库

**[⬆️ 返回顶部](#table-of-contents)**

<a id="dev-blogging-sites"></a>
## 开发者博客网站

  * [AyeDot](https://ayedot.com/) - 以现代多媒体短篇 Miniblog 的形式，免费向世界分享你的想法、知识和故事。
  * [BearBlog](https://bearblog.dev/) - 极简、基于 Markdown 的博客和网站构建器。
  * [Dev.to](https://dev.to/) - 程序员分享想法、互相帮助成长的地方。
  * [Hashnode](https://hashnode.com/) - 面向开发者的无忧博客软件！
  * [Medium](https://medium.com/) - 对真正重要的事情进行更深入的思考。
  * [JustBlogged](https://justblogged.com) - 支持自定义域名、全球访问性能出色的免费博客平台。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="commenting-platforms"></a>
## 评论平台

  * [GraphComment](https://graphcomment.com/) - GraphComment 是一个评论平台，帮助你从网站受众中构建活跃的社区。
  * [IntenseDebate](https://intensedebate.com/) - 面向 WordPress、Tumblr、Blogger 等众多网站平台的功能丰富的评论系统。
  * [Remarkbox](https://www.remarkbox.com/) - 开源的托管评论平台，按你能承受的价格付费，"一位管理员管理少数几个域名，完全掌控行为与外观"。
  * [Utterances](https://utteranc.es/) - 基于 GitHub Issues 构建的轻量评论小组件。用 GitHub Issues 为博客文章、Wiki 页面等添加评论！

**[⬆️ 返回顶部](#table-of-contents)**

<a id="screenshot-apis"></a>
## 截图 API

  * [ApiFlash](https://apiflash.com) - 基于 Aws Lambda 和 Chrome 的截图 API。支持整页截图、捕获时机和视口尺寸。
  * [microlink.io](https://microlink.io/) - 它可将任何网站转化为数据，例如元标签规范化、精美链接预览、抓取能力或截图即服务。每天 50 次请求，每天都免费。
  * [PhantomJsCloud](https://PhantomJsCloud.com) - 浏览器自动化和页面渲染。免费版提供每天最多 500 页。自 2017 年起提供免费版。
  * [Ironfang Render](https://ironfang.com/render) - 总部位于英国的截图、PDF、图片、二维码和片段渲染 API，带可复用模板和签名 URL。每月 250 次免费渲染，无需支付信息即可开始。
  * [screenshotbase.com](https://screenshotbase.com) - 每月 300 张免费截图。从任意 URL 截图。快速、免费且可扩展。
  * [screenshotlayer.com](https://screenshotlayer.com/) - 捕获高度可定制的任意网站快照。每月免费 100 张快照
  * [screenshotmachine.com](https://www.screenshotmachine.com/) - 每月捕获 100 张快照，支持 png、gif 和 jpg，包括完整页面截图，而不仅是主页
  * [Screenshot Scout](https://screenshotscout.com/) - 面向开发者的截图 API。一次请求即可从任意 URL 获得干净、可用于生产的截图。免费版包含每月 200 张截图，永久有效。
  * [Shotpipe](https://shotpipe.io) - 面向静态网站构建的截图和 Open Graph 图片 API。免费版包含每月 100 次渲染，无需绑卡。缓存的渲染免费。
  * [thumbnail.ws](https://thumbnail.ws) - 用于生成网站缩略图的 API。每月免费 1,000 次请求。
  * [localscreenshot](https://localscreenshot.com) - 截图 API，可将任意公开页面转换为图片或 PDF，覆盖 227 个国家/地区，并隐藏 Cookie 横幅、广告和聊天小组件。也可作为 MCP 服务器运行，让 AI 智能体自行截图。免费版每月包含 50 张截图，无需绑卡。
  * [Shotlane](https://shotlane.dev) - 使用当前 Chrome 渲染任意网页的截图、干净 Markdown 和 PDF。可隐藏 Cookie 横幅、广告及其他弹窗，还有更多选项。免费账户每月提供 100 个额度，无需绑卡。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="flutter-related-and-building-ios-apps-without-mac"></a>
## Flutter 相关及无需 Mac 构建 IOS 应用

  * [CodeMagic](https://codemagic.io/) - Codemagic 是一款完全托管的移动应用 CI/CD 服务。你可以使用基于 GUI 的 CI/CD 工具进行构建、测试和部署。免费版每月提供 500 分钟，以及一台配备 2.3 GHz 和 8 GB 内存的 Mac Mini 实例。
  * [FlutLab](https://flutlab.io/) - FlutLab 是一款现代化的 Flutter 在线 IDE，也是创建、调试和构建跨平台项目的理想场所。使用 Flutter 构建 iOS（无需 Mac）和 Android 应用。
  * [FlutterFlow](https://flutterflow.io/) - FlutterFlow 是一款基于浏览器的拖放式界面，用于使用 flutter 构建移动应用。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="privacy-management"></a>
## 隐私管理

  * [Concord](https://www.concord.tech/) - 完整的数据隐私平台，包含同意管理、隐私请求处理（DSAR）和数据映射。免费版包含核心同意管理功能，也为经验证的开源项目免费提供更高级的套餐。
  * [Cookiefirst](https://cookiefirst.com/) - Cookie 横幅、审计和多语言同意管理解决方案。免费版提供一次扫描和一个横幅。
  * [Iubenda](https://www.iubenda.com/) - 隐私与 Cookie 政策以及同意管理。免费版提供有限的隐私和 Cookie 政策以及 Cookie 横幅。
  * [Ketch](https://www.ketch.com/) - 同意管理和隐私框架工具。免费版提供大多数功能，但访客数量有限。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="miscellaneous"></a>
## 杂项

  * [BinShare.net](https://binshare.net) - 创建并分享代码或二进制文件。可将其作为精美图片（例如用于 Twitter / Facebook 帖子）或链接（例如用于聊天或论坛）分享。
  * [Blynk](https://blynk.io) - 带 API 的 SaaS，用于控制、构建和评估 IoT 设备。免费开发者套餐含 5 台设备、免费云服务和数据存储。也提供移动应用。
  * [cron-job.org](https://cron-job.org) - 在线 cronjobs 服务。无限任务免费。
  * [Cronhooks](https://cronhooks.io/) - 安排定时或定期运行的 Webhook。免费版允许创建 5 个临时计划。
  * [FOSSA](https://fossa.com/) - 可扩展的端到端第三方代码管理服务，用于许可证合规和漏洞管理。
  * [Hook Relay](https://www.hookrelay.dev/) - 轻松为应用添加 Webhook 支持：代办式排队、带退避的重试和日志记录。免费版每天可投递 100 次，保留 14 天，并提供 3 个钩子端点。
  * [newreleases.io](https://newreleases.io/) - 通过电子邮件、Slack、Telegram、Discord 和自定义 Webhook 接收 GitHub、GitLab、Bitbucket、Python PyPI、Java Maven、Node.js NPM、Node.js Yarn、Ruby Gems、PHP Packagist、.NET NuGet、Rust Cargo 和 Docker Hub 新版本的通知。
  * [PDFMonkey](https://www.pdfmonkey.io/) - 在仪表盘中管理 PDF 模板，通过 API 调用动态数据并下载 PDF。每月提供 20 份免费文档。
  * [Pika Code Screenshots](https://pika.style/templates/code-image) - 使用扩展从代码片段和 VSCode 创建精美、可定制的截图。
  * [QuickType.io](https://quicktype.io/) - 从 JSON、schema 和 GraphQL 快速自动生成模型/类/类型/接口及序列化器，以便在任何编程语言中快速、安全地处理数据。将 JSON 转换为精美、类型安全的任意语言代码。
  * [readme.com](https://readme.com/) - 轻松创建精美文档，开源项目免费。
  * [redirect.pizza](https://redirect.pizza/) - 轻松管理重定向，支持 HTTPS。免费版包含 10 个来源和每月 100,000 次访问。
  * [redirection.io](https://redirection.io/) - 面向企业、营销和 SEO 的 HTTP 重定向管理 SaaS 工具。
  * [redirs.com](https://www.redirs.com/) — 轻松管理域名重定向，支持自动 SSL、分析和 URL 路径转发。基础使用免费（最多 5 个域名）。
  * [RedirHub](https://www.redirhub.com/) - API 优先的 URL 重定向基础设施，具备自定义名称服务器、边缘网络、HTTPS 和主动链接监控。免费版包含 2 个主机名、每月 100K 次请求、自动 SSL、路径转发和 REST API 访问。
  * [ReqBin](https://reqbin.com/) - 在线发送 HTTP 请求。常用请求方法包括 GET、POST、PUT、DELETE 和 HEAD。支持请求头和令牌身份验证。包含用于保存请求的基础登录系统。
  * [Smartcar API](https://smartcar.com) - 用于汽车的 API，可定位车辆、获取油箱和电池电量、里程表信息，以及解锁/锁定车门等。
  * [Splainly](https://splainly.app) - 创建用于销售和营销的产品解说视频。视频可免费创建并下载，或继续托管在 Splainly 上。视频会带有小型水印，支付 5 美元即可移除。
  * [Sunrise and Sunset](https://sunrisesunset.io/api/) - 获取指定经度和纬度的日出与日落时间。
  * [superfeedr.com](https://superfeedr.com/) - 符合 PubSubHubbub 标准的实时订阅源，支持导出和分析。免费版定制功能较少
  * [SurveyMonkey.com](https://www.surveymonkey.com) - 创建在线调查并在线分析结果。免费版每份调查最多允许 10 个问题和 100 条响应。
  * [SYNCDATE](https://syncdate.app) - 双向 Google Calendar 同步。免费版：2 个账户、无限事件。
  * [Versionfeeds](https://versionfeeds.com) - 为你喜爱的软件定制版本发布 RSS 订阅源。在一个订阅源中获取编程语言、库或常用工具的最新版本。（前 3 个订阅源免费）
  * [Keeper.sh](https://www.keeper.sh) - 日历同步工具，可让你的工作、个人、商务或学生日历保持同步。最多 2 个日历、3 个连接免费，并允许你的智能体或脚本每天最多调用 25 次以读取和修改日历。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="remote-desktop-tools"></a>
## 远程桌面工具

  * [Parsec](https://parsec.app/) - 可免费安装在无限数量的设备上（个人使用），并允许最多 20 个连接同时连到单台设备。（适合游戏/低延迟工作）
  * [AnyDesk](https://anydesk.com) - 免费支持 3 台设备，且会话数量和时长均无限制
  * [Getscreen.me](https://getscreen.me) - 免费支持 2 台设备，且会话数量和时长均无限制
  * [RemSupp](https://remsupp.com) - 按需支持和设备永久访问（每天免费 2 次会话）
  * [RustDesk](https://rustdesk.com/) - 面向所有人的开源虚拟/远程桌面基础设施！
  * [StarDesk](https://www.stardesk.net) - 面向工作和游戏的免费远程桌面，支持在 Windows、macOS、iOS 和 Android 上以 4K HDR/144fps 流式传输。
  * [DeviceView](https://deviceview.ai) - 通过点对点 WebRTC，在浏览器中远程查看并控制 Android、iOS、Windows、macOS 和 Linux（包括 Wayland）设备，无需现场操作，还支持自愈设备群的自动化。最多 5 台设备免费。

**[⬆️ 返回顶部](#table-of-contents)**

<a id="other-free-resources"></a>
## 其他免费资源

  * [get.localhost.direct](https://get.localhost.direct) - 更优秀的 `*.localhost.direct` 通配符公共 CA 签名 SSL 证书，适用于本地开发并支持子域名
  * [GitHub Education](https://education.github.com/pack) - 面向学生的免费服务集合。需要注册。
  * [Glob tester](https://globster.xyz/) - 用于设计和测试 glob 模式的网站，也提供学习 glob 模式的资源。
  * [Killer Coda](https://killercoda.com/) - 在浏览器中学习 Linux、Kubernetes、容器、编程、DevOps、网络的交互式练习场
  * [Microsoft 365 Developer Program](https://developer.microsoft.com/microsoft-365/dev-program) - 获取构建 Microsoft 365 平台解决方案所需的免费沙盒、工具和其他资源。订阅为期 90 天的 [Microsoft 365 E5 Subscription](https://www.microsoft.com/microsoft-365/enterprise/e5)（不含 Windows），且可续订。如果你在开发中保持活跃（通过遥测数据和算法衡量），订阅就会续期。
  * [MySQL Visual Explain](https://mysqlexplain.com) - 易于理解且免费的 MySQL EXPLAIN 输出可视化工具，用于优化慢查询。
  * [RedHat for Developers](https://developers.redhat.com) - 开发者可免费使用 RHEL、OpenShift、CodeReady 等 Red Hat 产品。仅限个人套餐。还提供免费电子书供参考。
  * [sandbox.httpsms.com](https://sandbox.httpsms.com) - 免费发送和接收测试短信。
  * [SimpleBackups.com](https://simplebackups.com/) - 服务器和数据库（MySQL、PostgreSQL、MongoDB）备份自动化服务，可直接存储到云存储提供商（AWS、DigitalOcean 和 Backblaze）。提供一个备份的免费套餐。
  * [SimpleRestore](https://simplerestore.io) - 轻松恢复 MySQL 备份。无需代码或服务器，即可将 MySQL 备份恢复到任意远程数据库。
  * [SnapShooter](https://snapshooter.com/) - 面向 DigitalOcean、AWS、LightSail、Hetzner 和 Exoscale 的备份解决方案，支持将数据库、文件系统和应用直接备份到基于 s3 的存储。免费版为一个资源提供每日备份。
  * [VPS Snaps](https://vpssnaps.com) - 在 8 家云服务商之间自动备份服务器并创建快照，存储在你自己的存储桶或 Google Drive 中。免费版：1 台服务器、每日备份，无需信用卡。

**[⬆️ 返回顶部](#table-of-contents)**
