Serverless 框架和生态
以下为CNCF(云原生计算基金会, 致力于Github上的快速成长的开源技术的推广，如Kubernetes、Prometheus、Envoy等)发布的Serverless全景图
![image](https://user-images.githubusercontent.com/4131679/190892829-34697ab0-57bb-4304-b55c-6fc77c598d60.png)
(1) 工具 : 主要包括补齐Serverlss 周边能力的工具，例如提供监控、排障能力的Dashbird和Thundrq

    (2)框架:  主要包括部署Serverless资源的成熟框架。框架通常遵循某一套规范(例如YAML)对资源进行抽象描述，通过框架可以进一步降低Serverless的使用门槛，开发人员可以快速开发、构建Serverless应用。

    (3)托管平台: 主要指云服务商提供的产品化Serverless计算平台。这类平台提供计算资源的完全托管，同时会进行商业化的计费，例如AWS的Lambda

    (4)开放平台: 主要包括开源的Serverless平台，可以提供私有化的安装和部署，支持灵活定制， 例如Knative和Kubeless

    (5)安全: 主要为Serverless 提供安全相关的解决方案， 提供从Serverless应用到运行时层面的安全防护，如持续的漏洞扫描、攻击检测、权限控制。

