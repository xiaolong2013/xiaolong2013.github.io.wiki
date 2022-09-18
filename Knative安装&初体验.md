## 一、环境
Platform: linux/amd64

K8s: v1.20.6-tke.4  

Istio: 1.11.4

## 二、安装步骤
1.安装Serving组件
```
# serving CRD组件
kubectl apply -f https://github.com/knative/serving/releases/download/knative-v1.1.4/serving-crds.yaml
# serving核心组件
kubectl apply -f https://github.com/knative/serving/releases/download/knative-v1.1.0/serving-core.yaml
# istio网络组件
kubectl apply -f https://github.com/knative/net-istio/releases/download/knative-v1.1.0/net-istio.yaml
```
2.安装Eventing组件
```
# eventing核心组件
kubectl apply -f https://github.com/knative/eventing/releases/download/knative-v1.1.0/eventing-core.yaml
# eventing-Broker组件
kubectl apply -f https://github.com/knative/eventing/releases/download/knative-v1.1.0/mt-channel-broker.yaml
# eventing-Channel组件
kubectl apply -f https://github.com/knative/eventing/releases/download/knative-v1.1.0/in-memory-channel.yaml
```
安装完毕后, 如下图所示。
![image](https://user-images.githubusercontent.com/4131679/190894503-d9a1f0eb-3978-42bd-99e4-b713562b5d27.png)
## 三、Serving初体验
###  1. 创建Knative Service
autoscale是一个go服务，这里配置每个pod负责10个请求，根据不同的请求速率knative会帮我们扩缩容
```
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: autoscale-go
  namespace: default
spec:
  template:
    metadata:
      annotations:
        # 每个pod负责10个请求
        autoscaling.knative.dev/target: "10"
    spec:
      containers:
      - image: gcr.io/knative-samples/autoscale-go:0.1
```
### 2.  使Knative Service生效
```
elliot@localhost knative-docs % kubectl apply -f service.yaml
elliot@localhost knative-docs % kubectl get ksvc autoscale-go                        
NAME           URL                                                   LATESTCREATED        LATESTREADY          READY   REASON
autoscale-go   http://autoscale-go.default.192.168.38.240.sslip.io   autoscale-go-00001   autoscale-go-00001   True
```
保存后可以看到Knative 已经帮我们生成了URL，使用curl访问后如下图所示:
![image](https://user-images.githubusercontent.com/4131679/190894572-edc0ab6f-d533-4431-8b4f-203b6a669a86.png)
### 3. 模拟并发请求
```
hey -z 30s -c 50 \
"[http://autoscale-go.default.192.168.38.240.sslip.io?sleep=100&prime=10000&bloat=5"](http://autoscale-go.default.192.168.38.240.sslip.io/?sleep=100&prime=10000&bloat=5) \
&& kubectl get pods
```
可以看到knative自动启动了一批pod去处理这些请求，输出的测试结果: 最小响应时间0.1s，最大响应时间4.79s
![image](https://user-images.githubusercontent.com/4131679/190894609-fcb60935-82ac-4f10-8836-9abda85c8343.png)
## 四、Eventing初体验
### 1.创建新的namespace
```
kubectl create namespace knative-event-example
```
### 2. 创建Broker并保存
```
apiVersion: eventing.knative.dev/v1
kind: Broker
metadata:
 name: default
 namespace: knative-event-example
```
保存后可以看到broker已经是就绪状态
```
elliot@localhost ~ % kubectl -n knative-event-example get broker default
 
NAME      URL                                                                                      AGE   READY   REASON
default   http://broker/-ingress.knative-eventing.svc.cluster.local/knative-event-example/default   1m    True
```
### 3. 创建事件消费者(Consumer)
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-display
  namespace: knative-event-example
spec:
  replicas: 1
  selector:
    matchLabels: &labels
      app: hello-display
  template:
    metadata:
      labels: *labels
    spec:
      containers:
        - name: event-display
          image: gcr.io/knative-releases/knative.dev/eventing/cmd/event_display
 
---
 
kind: Service
apiVersion: v1
metadata:
  name: hello-display
  namespace: knative-event-example
spec:
  selector:
    app: hello-display
  ports:
  - protocol: TCP
    port: 80
    targetPort: 8080
```
创建后可以看到消费者已就绪
```
elliot@localhost ~ % kubectl -n knative-event-example get deployments hello-display
NAME            READY   UP-TO-DATE   AVAILABLE   AGE
hello-display   1/1     1            1           1m
```
### 3. 创建事件触发器(Trigger)

```
apiVersion: eventing.knative.dev/v1
kind: Trigger
metadata:
  name: hello-display
  namespace: knative-event-example
spec:
  broker: default
  filter:
    attributes:
      type: greeting
  subscriber:
    ref:
     apiVersion: v1
     kind: Service
     name: hello-display
```
创建后可以看到触发器也已经处于就绪状态
```
elliot@localhost ~ % kubectl -n knative-event-example get triggers
NAME              BROKER    SUBSCRIBER_URI                                                   AGE   READY   REASON  
hello-display     default   http://hello/-display.knative-event-example.svc.cluster.local     1m   True
```
### 4. 创建Pod作为生产者
```
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: curl
  name: curl
  namespace: knative-event-example
spec:
  containers:
    # This could be any image that we can SSH into and has curl.
  - image: radial/busyboxplus:curl
    imagePullPolicy: IfNotPresent
    name: curl
    resources: {}
    stdin: true
    terminationMessagePath: /dev/termination-log
    terminationMessagePolicy: File
    tty: true
```
### 5.在Pod中发送事件
a. 首先进入Pod的终端
```
elliot@localhost ~ % kubectl -n knative-event-example attach curl -it
Defaulting container name to curl.
Use 'kubectl describe pod/curl -n knative-event-example' to see all of the containers in this pod.
If you don't see a command prompt, try pressing enter.
[ root@curl:/ ]$
```
b. 发送一个事件请求
```
curl -v "[http://broker-ingress.knative-eventing.svc.cluster.local/knative-event-example/default"](http://broker-ingress.knative-eventing.svc.cluster.local/knative-event-example/default) \
-X POST \
-H "Ce-Id: say-hello" \
-H "Ce-Specversion: 1.0" \
-H "Ce-Type: greeting" \
-H "Ce-Source: not-sendoff" \
-H "Content-Type: application/json" \
-d '{"msg":"Hello Knative!"}'
```
![image](https://user-images.githubusercontent.com/4131679/190894731-eff5807f-f9ea-4e1c-b8b1-179eb2aa0dbf.png)
### 6. 验证结果
通过查看消费者日志确定事件是否成功消费

```
kubectl -n knative-event-example logs -l app=hello-display --tail=100
```
可以看到Pod已经有了事件消费后的日志，表明事件已经成功消费
![image](https://user-images.githubusercontent.com/4131679/190894772-3ae21f8a-ab54-4375-be36-a7b354da1e7e.png)


















































