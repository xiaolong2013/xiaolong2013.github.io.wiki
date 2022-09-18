一、Knative Eventing&Knative Serving(Midway oss服务)结合实践
Knative Eventing 使用标准的 HTTP POST 请求在事件生产者和接收者之间发送和接收事件。这些事件符合[CloudEvents 规范](https://github.com/cloudevents/spec/blob/v1.0.1/spec.md#extension-context-attributes)，允许以任何编程语言创建、解析、发送和接收事件。
[Brokers](https://knative.dev/docs/eventing/broker/)和[Triggers](https://knative.dev/docs/eventing/broker/triggers/)提供了一个“事件网格”模型，它允许事件生产者将事件传递给Broker，然后Broker 使用Triggers 将它们统一分发给消费者。

这带来了以下好处：
        1、消费者可以注册特定类型的事件，而无需直接与事件生产者协商。
        2、底层平台可以使用指定的过滤条件优化事件路由。
![image](https://user-images.githubusercontent.com/4131679/190891733-3476bb00-7f5b-478c-a263-3aaf66a178da.png)
![image](https://user-images.githubusercontent.com/4131679/190891736-4676aee9-58da-4682-b5fc-e99144205edd.png)
1、创建一个简单的broker`apiVersion: eventing.knative.dev/v1
kind: Broker
metadata:
 name: default
 namespace: knative-event-example`