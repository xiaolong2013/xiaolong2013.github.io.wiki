## 一、Knative是什么
Knative 是 Google 在 2018 的 Google Cloud Next 大会上发布的一款基于Kubernetes 的 Serverless 框架。

Knative 一个很重要的目标就是制定云原生、跨平台的 Serverless 编排标准。

Knative 是通过整合容器构建（或者函数 )、工作负载管理（和动态扩缩）以及事件模型这三者来实现的这一 Serverless 标准。

Knative 社区的主要贡献者有 Google、Pivotal、IBM、Red Hat。可见其阵容强大，CloudFoundry、OpenShift 这些 PAAS 提供商都在积极的参与 Knative 的建设。

## 二、Knative 出现的背景
在 Knative 之前社区已经有很多 Serverless 解决方案，如下所示这些：

 kubeless
 Fission
 OpenFaaS
Apache OpenWhisk
 ...
除了上面这些社区的开源解决方案以外各大云厂商也都有各自的 FAAS 产品的
实现比如：

AWS Lambda
Google Cloud Functions
Microsoft Azure Functions
阿里云的函数计算
业务代码部署到 Serverless 平台上就离不开源码的编译、部署和事件的管理。

然而无论是开源的解决方案还是各公有云的 FAAS 产品大家的实现方式大家都各不相同，缺乏统一的标准导致市场呈现碎片化，因此无论选择哪一个方案都面临供应商绑定的风险。

没有统一的标准、市场的碎片化这对云厂商来说用户 Serverless 上云就比较困难，对于 PAAS 提供商来说很难做一个通用的 PAAS 平台给用户使用。

(Ps: 云厂商为了提升用户上云的积极性所以需要统一标准的Serverless框架)

基于这样的背景 Google 牵头联合 Pivotal、IBM、Red Hat 等发起了 Knative 项目。

我们看一下在 Knative 体系下各个角色的协作关系：
![image](https://user-images.githubusercontent.com/4131679/190894230-cd26618a-eb2f-4634-8e90-1214b2da6a3f.png)
 *  Developers: Serverless 服务的开发人员可以直接使用原生的 Kubernetes API 基于Knative 部署 Serverless 服务
 *  Contributors: 主要是指社区的贡献者
 *  Operators: Knative 可以被集成到任何支持的环境中，比如：云厂商、或者企业内部。目前 Knative 是基于 Kubernetes 来实现的，有 Kubernetes 的地方就可以部署 Knative
 *  Users: 终端用户通过 Istio 网关访问服务，或者通过事件系统触发 Knative 中的Serverless 服务

## 三、核心组件
Knative 主要由 Serving 和 Eventing 核心组件构成。
通过 Serving 部署容器并提供通用的服务模型，同时以 Eventing 提供事件全局订阅、传递和管理能力，实现事件驱动。
除此之外使用 Tekton 作为 CI/CD 构建工具，提供云原生“从源代码到容器”的镜像构建能力。
### Serving
Knative 作为 Severless 框架最终是用来提供服务的，那么 Knative Serving 应运而生。

Knative Serving 构建于 Kubernetes 和 Istio等网络框架 之上，为  Serverless 应用提供部署和服务支持。

其特性如下：
*  快速部署 Serverless 容器
* 支持自动扩缩容和缩到 0 实例
* 基于多个网络层组件，包括 Contour、Kourier 和 Istio，以便集成到现有环境中
* 支持部署代码和配置的时间点快照
为了控制K8s集群serverless服务的行为方式， Knative Serving 中定义了以下 CRD 资源：
1. Service: 自动管理工作负载整个生命周期。负责创建 Route、Configuration以及 Revision 资源。通过 Service 可以指定路由流量使用最新的 Revision还是固定的 Revision
2. Route：负责映射网络端点到一个或多个 Revision。可以通过多种方式管理流量, 包括灰度流量和重命名路由。
3. Configuration: 负责保持 Deployment 的期望状态，提供了代码和配置之间清晰的分离，并遵循应用开发的 12 要素。修改一次 Configuration 产生一个Revision。
4. Revision: Revision资源是对工作负载进行的每个修改的代码和配置的时间点快照。Revision 是不可变对象，可以长期保留。
![image](https://user-images.githubusercontent.com/4131679/190894334-d23261aa-72fd-48f3-8215-3e267879ad3c.png)
### Eventing
Knative Eventing 旨在满足云原生开发中通用需求 , 以提供可组合的方式绑定事件源和事件消费者。
* 事件驱动开发模式
  Knative Eventing 提供了用于将事件从生产者路由到下游消费者的工具，使开发人员能够使用事件驱动(event-drive)模型开发应用。
* 松耦合，可独立开发和部署
  Knative Eventing 资源是松耦合的，可以彼此独立地开发和部署。任何事件的生产者（事件源）可以先于事件的消费者监听之前产生事件，同样事件的消费者可以先于事件产生之前监听事件。
* 支持第三方的服务对接该 Eventing 系统
  Knative Eventing 使用标准 HTTP POST 请求在事件创建者和接收器之间发送和接收事件。这些事件符合 CloudEvents 规范，该规范支持使用任何编程语言创建、解析、发送和接收事件。
* 确保跨服务的互操作性
  其他服务可以连接到 Knative Eventing 系统。这些服务可以执行以下功能：
  a. 创建新应用程序不需要修改生产者或消费者的代码
  b. 从生产者订阅特定子集的事件

Eventing 主要由事件源（Event Source）、事件处理（Flow）以及事件消费者（Event Consumer）三部分构成。
![image](https://user-images.githubusercontent.com/4131679/190894370-c3589097-a845-4bf8-984d-5041d4e1ed82.png)
### 事件源（[Event Source](https://knative.dev/docs/eventing/sources/)）
当前支持包括但不限于以下几种类型的事件源：
* ApiserverSource：每次创建或更新 Kubernetes 资源时，ApiserverSource都会触发一个新事件
* GitHubSource：GitHub 操作时，GitHubSource 会触发一个新事件
* GcpPubSubSource：GCP 云平台 Pub/Sub 服务会触发一个新事件
* AwsSqsSource：Aws 云平台 SQS 服务会触发一个新事件
* ContainerSource: ContainerSource 将实例化一个容器，通过该容器产生事件
* CronJobSource: 通过 CronJob 产生事件
* KafkaSource: 接收 Kafka 事件并触发一个新事件
* CamelSource: 接收 Camel 相关组件事件并触发一个新事件
### 事件接收 / 转发（[Flow](https://knative.dev/docs/eventing/flows/)）
 当前 Knative 支持如下事件接收处理：
*直接事件接收
通过事件源直接转发到单一事件消费者。支持直接调用 Knative Service 或者Kubernetes Service 进行消费处理。这样的场景下，如果调用的服务不可用，事件源负责重试机制处理。
*通过事件通道 ([Channel](https://knative.dev/docs/eventing/channels/)) 以及事件订阅 (Subscriptions) [转发事件处理](https://knative.dev/docs/eventing/event-delivery/)
这样的情况下，可以通过 Channel 保证事件不丢失并进行缓冲处理，通过Subscriptions 订阅事件以满足多个消费端处理。
*通过 [Brokers](https://knative.dev/docs/eventing/broker/) 和 [Triggers](https://knative.dev/docs/eventing/broker/triggers/) 支持事件消费及过滤机制从 v0.5 开始，Knative Eventing 定义 Broker 和 Trigger 对象，实现了对事件进行过滤（亦如通过 ingress 和 ingress controller 对网络流量的过滤一样）。
通过定义 Broker 创建 Channel，通过 Trigger 创建 Channel 的订阅（subscription），并产生事件过滤规则。
### 事件消费者（Event Consumer）
为了满足将事件发送到不同类型的服务进行消费，Knative Eventing 通过多个k8s 资源定义了两个通用的接口：
*  Addressable 接口
提供可用于事件接收和发送的 HTTP 请求地址，并通过status.address.hostname 字 段 定 义。 作为一种特殊情况，Kubernetes Service 对象也可以实现 Addressable 接口
* Callable 接口
接收通过 HTTP 传递的事件并转换事件。可以按照处理来自外部事件源事件的相同方式，对这些返回的事件做进一步处理
  
当前 Knative 支持通过 Knative Service 或者 Kubernetes Service 进行消费事件。

另外针对事件消费者，如何事先知道哪些事件可以被消费？

Knative Eventing提供 Registry 事件注册机制 , 事件消费者可以事先通过Registry 获得哪些 Broker 中的事件类型可以被消费。

