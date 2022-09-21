## 基于 Knative Serverless 技术实现天气服务
### 整体流程图
![image](https://user-images.githubusercontent.com/4131679/190892097-da114ed0-b561-4a5c-89d8-c61a63ac240c.png)
* 通过 CronJob 事件源，每隔 1分钟定时发送定时事件，将天气信息，存储更新到文件
* 提供 RESTful API 查询天气信息
* 基于 ContainerSource 用nodejs写的自定义事件源
* 通过 Broker/Trigger 和 souce-service 事件驱动模型 ，订阅天气信息
* 根据订阅收到的天气信息进行企业微信通知。
### 1.1 根据以上的需求 拆分出的服务为 weather-service、weather-store、weather-event-source、weather-wechat-notify 四个服务
![image](https://user-images.githubusercontent.com/4131679/190892118-9eb9ba6e-b9ca-43ab-99e9-3736460c3f84.png)
****weather-store 主要是接受从 cronjob 事件更新存储天气信息，存为 文件 data.json****
逻辑部分
![image](https://user-images.githubusercontent.com/4131679/190892129-b12161a2-dbb1-4b88-90a5-bfa499e7202d.png)
天气Api 为 高德开放api 需自己申请开通服务
踩坑点:
  需要引入cloudEvents包 主要处理云事件的相关操作
``` 
const receivedEvent = HTTP.toEvent({ headers: req.headers, body: req.body });
1.需要对事件做转化
2.接受事件是用 post 接受 不是 Emitter.on('cloudevent', emit);
```
部署:
     (1) weather-store.yaml
```
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: weather-store
  namespace: default
spec:
  template:
    metadata:
      labels:
        app: weather-store
      annotations:
        autoscaling.knative.dev/minScale: "1"
        #autoscaling.knative.dev/maxScale: "20"
        #autoscaling.knative.dev/target: "100"
    spec:
      containers:
        #- image: gcr.io/knative-releases/knative.dev/eventing-contrib/cmd/event_display
        - image: testdocker1498/test-docker:v4
          ports:
            - name: http1
              containerPort: 3001  # 端口为8080的时候服务起不起来
          # env:
          # - name: isTest
          #   value: 'true'
```

  (2). weather-cronjob.yaml
```
apiVersion: sources.knative.dev/v1
kind: PingSource
metadata:
  name: weather-cronjob
  namespace: default
spec:
  schedule: "*/1 * * * *"
  contentType: 'application/json'
  data: '{"message": "sync"}'
  sink:
   ref: 
      apiVersion: serving.knative.dev/v1
      kind: Service
      name: weather-store
```
注意点

     schedule: 只有5位 即从分钟开始定时任务

     cronjobsource 已经不存在了 用 PingSource 代替 

![image](https://user-images.githubusercontent.com/4131679/190892205-0c64f46e-8cfa-4030-b27b-77c1b59825a3.png)
### 接下来开始部署 weather-store 和 weather-cronjob
![image](https://user-images.githubusercontent.com/4131679/190892219-942911cd-6b05-417a-b4d1-157b1d72509d.png)
### 以上服务 正常 启动: 通过查看日志 能正常打印出日志 服务运行正常
![image](https://user-images.githubusercontent.com/4131679/190892237-a6a5a6e9-1768-4a3b-8f1c-99442c0a8a3a.png)
### 通过查看服务 data.json 也已经生成
![image](https://user-images.githubusercontent.com/4131679/190892253-c7464128-e75a-4bfe-be78-84ab9db7c28c.png)
### 2.2  weather-service 主要对外提供接口服务，查询天气信息
![image](https://user-images.githubusercontent.com/4131679/190892263-080f05d9-5895-4c11-afa7-f8b878e91a87.png)
weather-service.yaml
```
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: weather-service
  namespace: default
spec:
  template:
    metadata:
      labels:
        app: weather-service
      annotations:
        autoscaling.knative.dev/minScale: "1"
        #autoscaling.knative.dev/maxScale: "20"
        #autoscaling.knative.dev/target: "100"
    spec:
      containers:
        - image: testdocker1498/test-docker:v3
          ports:
            - name: http1
              containerPort: 3000  # 端口为8080的时候服务起不起来
          env:
          - name: isTest
            value: 'true'
```
部署&验证
![image](https://user-images.githubusercontent.com/4131679/190892289-1ece772a-33c8-4536-9be2-2cdf28299b61.png)
![image](https://user-images.githubusercontent.com/4131679/190892294-10d26fb7-d28c-47da-85de-4cc093706adc.png)
### 2.3 weacher-event-source 自定义事件源
![image](https://user-images.githubusercontent.com/4131679/190892297-2246813b-2171-403f-8887-514bc3abe25c.png)
![image](https://user-images.githubusercontent.com/4131679/190892300-88f68606-47b6-4a72-ab11-eab2fa01550b.png)
weather-event-source.yaml
```
apiVersion: sources.knative.dev/v1
kind: ContainerSource
metadata:
  name: weather-event-source
spec:
  template:
    spec:
      containers:
        - image: testdocker1498/test-docker:v5
          name: weatherevent
  sink:
    ref:
      apiVersion: serving.knative.dev/v1
      kind: Service
      name: weather-notify
```
### 2.4 weather-wechat-notify  主要是企业微信 发送通知
![image](https://user-images.githubusercontent.com/4131679/190892318-ff2b9d3d-3d97-41da-8975-49b9f18af9d9.png)
注意点 不需要对 req header 和 body 做转化
weather-notify.yaml
```
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: weather-notify
  namespace: default
spec:
  template:
    metadata:
      labels:
        app: weather-notify
      annotations:
        autoscaling.knative.dev/minScale: "1"
        #autoscaling.knative.dev/maxScale: "20"
        #autoscaling.knative.dev/target: "100"
    spec:
      containers:
        - image: testdocker1498/test-docker:v6
          ports:
            - name: http1
              containerPort: 3003  # 端口为8080的时候服务起不起来
          env:
          - name: isTest
            value: 'true'
```
部署 &  验证  当服务启动的时候 能正常发出去消息  天气通知服务也能接受请求并通过企业微信通知
![image](https://user-images.githubusercontent.com/4131679/190892344-a25b6b02-53d8-4dde-a21e-c3be5e33f447.png)
![image](https://user-images.githubusercontent.com/4131679/190892352-67ecf172-bce9-42ad-9cba-923e01606053.png)
![image](https://user-images.githubusercontent.com/4131679/190892359-3b1db3b5-0c8a-4c86-91ff-18a3535b4f85.png)
### 2.5 Trigger/Broker 事件模型驱动
(1)  weather-broker.yaml
```
apiVersion: eventing.knative.dev/v1
kind: Broker
metadata:
  name: weather-broker
  namespace: default`
 (2) weather-trigger.yaml
`apiVersion: eventing.knative.dev/v1
kind: Trigger
metadata:
  name: weather-trigger
  namespace: default
spec:
  broker: weather-broker
  subscriber:
    ref:
      apiVersion: serving.knative.dev/v1
      kind: Service
      name: weather-notify
```
(3) weather-event-source.yaml
```
apiVersion: sources.knative.dev/v1
kind: ContainerSource
metadata:
  name: weather-event-source
spec:
  template:
    spec:
      containers:
        - image: testdocker1498/test-docker:v5
          name: weather-event
          # args:
          #   - --K_SINK=http://broker-ingress.knative-eventing.svc.cluster.local
  sink:
    ref:
      # apiVersion: serving.knative.dev/v1
      # kind: Service
      # name: weather-notify
      apiVersion: eventing.knative.dev/v1
      kind: Broker
      name: weather-broker
```
(4) weather-notify.yaml
```
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: weather-notify
  namespace: default
spec:
  template:
    metadata:
      labels:
        app: weather-notify
      annotations:
        autoscaling.knative.dev/minScale: "1"
        #autoscaling.knative.dev/maxScale: "20"
        #autoscaling.knative.dev/target: "100"
    spec:
      containers:
        - image: testdocker1498/test-docker:v6
          ports:
            - name: http1
              containerPort: 3003  # 端口为8080的时候服务起不起来
          env:
            - name: wechaturl
              value: 'https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=1a0c21ad-96e1-4793-8092-6eefa8ac3017'
            - name: date
              value: '2022-03-03'
            - name: dayweather
              value: '晴天☀️'
            - name: msg
              value: '阳光明媚'
```
## 部署 & 验证
![image](https://user-images.githubusercontent.com/4131679/190892428-c297c3aa-445c-4f5d-899f-4cbd2e930fa0.png)
![image](https://user-images.githubusercontent.com/4131679/190892435-e95b51a7-8a9d-451e-98e0-7776e119f01c.png)
![image](https://user-images.githubusercontent.com/4131679/190892442-452b215f-07c0-41fd-a1f1-b1cfaea6f0b3.png)




