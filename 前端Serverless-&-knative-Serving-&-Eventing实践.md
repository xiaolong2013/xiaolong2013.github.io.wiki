一、Knative Eventing&Knative Serving(Midway oss服务)结合实践
Knative Eventing 使用标准的 HTTP POST 请求在事件生产者和接收者之间发送和接收事件。这些事件符合[CloudEvents 规范](https://github.com/cloudevents/spec/blob/v1.0.1/spec.md#extension-context-attributes)，允许以任何编程语言创建、解析、发送和接收事件。
[Brokers](https://knative.dev/docs/eventing/broker/)和[Triggers](https://knative.dev/docs/eventing/broker/triggers/)提供了一个“事件网格”模型，它允许事件生产者将事件传递给Broker，然后Broker 使用Triggers 将它们统一分发给消费者。

这带来了以下好处：
        1、消费者可以注册特定类型的事件，而无需直接与事件生产者协商。
        2、底层平台可以使用指定的过滤条件优化事件路由。
![image](https://user-images.githubusercontent.com/4131679/190891733-3476bb00-7f5b-478c-a263-3aaf66a178da.png)
![image](https://user-images.githubusercontent.com/4131679/190891736-4676aee9-58da-4682-b5fc-e99144205edd.png)
1、创建一个简单的broker
```
apiVersion: eventing.knative.dev/v1
kind: Broker
metadata:
 name: default
 namespace: knative-event-example
```
```
kubectl apply -f broker.yml
```
![image](https://user-images.githubusercontent.com/4131679/190891856-9612eb6e-a955-4250-92a9-edd45bf72244.png)
2、创建trigger
```
apiVersion: eventing.knative.dev/v1
kind: Trigger
metadata:
  name: nodejs-hello-test-trigger
  namespace: knative-event-example  # broker需与trigger在一个命名空间
spec:
  broker: default # 关联的broker
  filter:
    attributes:
      type: http # 过滤的事件类型，只有http类型的事件才去触发 消费者
  subscriber:  #  订阅者，订阅事件消费者
    ref:
     apiVersion: serving.knative.dev/v1 # 此处关联的是knative serving service，所有apiVersion是kanative的。
     kind: Service
     name: nodejs-hello-test # 发布的midway oss服务
     namespace: ins-frontend-console-test
    uri: /bapi/ins-oss-biz/oss/uploadFile  # 触发器默认会触发 我们oss服务的/bapi/ins-oss-biz/oss/uploadFile路径。 不设置url的话会触发根路径
```    
```
kubectl apply -f trigger.yml
```
![image](https://user-images.githubusercontent.com/4131679/190891889-2b141f8a-59a0-47f9-8602-8d8d423f0d7b.png)
3、创建事件并验证服务。
进入一个pod终端, 这里使用辰良之前创建好的curl pod
![image](https://user-images.githubusercontent.com/4131679/190891898-88fc3d6f-480e-404d-9b66-5d05d4ac7dba.png)
利用curl模拟事件源发送事件, 类型为'http'
```
curl -i  "http://broker-ingress.knative-eventing.svc.cluster.local/knative-event-example/default"\
-X POST\
-H "Ce-datacontenttype: application/json"\
-H 'Ce-Data: {"authorization":"eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ7XCJtZXJjaGFudENvZGVcIjpcIjQyNTg2MTg4XCIsXCJtZXJjaGFudElkXCI6XCIxXCIsXCJtZXJjaGFudE5hbWVcIjpcInRlc3RcIn0iLCJpc3MiOiJhdXRoIiwiYXVkIjoiIiwiaWF0IjoxNjQ2MTE0MDgyLCJleHAiOjE2NDYxMjEyODJ9.2jxvfLHGTA5NQ94o0VwV_h42lZzbzjqslX4nkJdFVoA", "cookie": "c-token=eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ7XCJtZXJjaGFudENvZGVcIjpcIjQyNTg2MTg4XCIsXCJtZXJjaGFudElkXCI6XCIxXCIsXCJtZXJjaGFudE5hbWVcIjpcInRlc3RcIn0iLCJpc3MiOiJhdXRoIiwiYXVkIjoiIiwiaWF0IjoxNjQ2MTE0MDgyLCJleHAiOjE2NDYxMjEyODJ9.2jxvfLHGTA5NQ94o0VwV_h42lZzbzjqslX4nkJdFVoA"}'\
-H "Ce-Id: say-hello"\
-H "Ce-Specversion: 1.0"\
-H "Ce-Type: http"\
-H "Ce-Source: not-sendoff"\
-F 'file=@aaa.json'\
-F bizType=product
```

请求broker必须为Post请求
发送的CloudEvent参数都放在http header里面，且以Ce/ce开头,    如事件类型type, 要用’Ce-Type‘字段
不符合CloudEvent规范的参数一滤不会透传到我们的服务，比如'authorization'字段，这里将我们服务需要用到的一些扩展字段放在CloudEvent  data字段里面了，服务内通过’Ce-Data‘字段获取。(如果不想放在Ce-Data里面的话，可以使用扩展属性，以’Ce-‘开头的header都会被转发)

![image](https://user-images.githubusercontent.com/4131679/190891920-9b536b6c-3216-41a0-a2d8-c324b2608406.png)
此时我们的服务被knative serving动态创建了出来
![image](https://user-images.githubusercontent.com/4131679/190891927-f2aca8d3-8c1d-4b0c-8215-ec0e76bfa39e.png)
查看我们服务的日志, 发现事件已经最终触发到我们的服务，并成功返回上传的oss链接
![image](https://user-images.githubusercontent.com/4131679/190891934-d4eecb77-e966-484d-9448-d07252825353.png)


