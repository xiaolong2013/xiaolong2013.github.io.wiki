## 一. 部署代码 为了区分不同的版本号 用 RESOURCE 标记
```
const express = require('express')
const app = express()
const port = 3333
const version = process.env.RESOURCE;
app.get('/', (req, res) => {
  res.end(`welcome to  ${version}  app \n`);
})
 
 
app.get('/home', (req, res) => {
    res.send('Hello World!')
})
 
app.listen(port, () => {
  console.log(`Example app listening on port ${port}`, `http://localhost:${port}`)
})
```
## 二. 打包代码 上传镜像仓库
![image](https://user-images.githubusercontent.com/4131679/190893751-00acb79e-9472-4771-9111-f7c1425f1a6e.png)
## 三. 部署 版本一  revision-v1
```
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
 name: traffic-example
 namespace: default
spec:
 template:
   metadata:
     name: traffic-example-v1
   spec:
     containers:
     - image: registry.akulaku.com/insurance/traffic-example
       ports:
            - name: http1
              containerPort: 3333
       env:
         - name: RESOURCE
           value: v1
       readinessProbe:
         httpGet:
           path: /
```
执行 kubectl apply -f revision-v1.yaml 完成部署
![image](https://user-images.githubusercontent.com/4131679/190893772-24988766-55cc-4ecb-b61f-0a087e1f2f0f.png)
首次部署 会创建出一个 traffic-example-v1 的 Revision  并且把 100%的流量打到traffic-example-v1 上
Serving的各个资源的关系图
![image](https://user-images.githubusercontent.com/4131679/190893787-ee381cb8-e061-400f-8706-75fd323bd1eb.png)
通过命令查看一下 revision-v1.yaml 的各个资源的 配置
Knative Service
```
kubectl get ksvc traffic-example --output yaml
```
Knative Configuration
```
kubectl get configuration -l "serving.knative.dev/service=traffic-example" --output yaml
```
Knative Route

```
kubectl get route -l "serving.knative.dev/service=traffic-example" --output yaml
```
Knative Revison
```
kubectl get revision -l "serving.knative.dev/service=traffic-example" --output yaml
```
测试 v1 版本
![image](https://user-images.githubusercontent.com/4131679/190893850-491a11d3-aeaa-4ae3-baa2-7c313c58f910.png)
灰度 20%的流量到v2   revison-v2.yaml
```
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: traffic-example
  namespace: default
spec:
  template:
    metadata:
      name: traffic-example-v2
    spec:
      containers:
      - image: registry.akulaku.com/insurance/traffic-example
        ports:
            - name: http1
              containerPort: 3333
        env:
          - name: RESOURCE
            value: v2
        readinessProbe:
          httpGet:
            path: /
  traffic:
  - tag: v1
    revisionName: traffic-example-v1
    percent: 80
  - tag: v2
    revisionName: traffic-example-v2
    percent: 20
  - tag: latest
    latestRevision: true
    percent: 0
```
部署 revision-v2.yaml
![image](https://user-images.githubusercontent.com/4131679/190893868-56a12323-14c1-4843-ac16-b6f0c48c60e1.png)
开始测试  最后得到的结果基本是 8:2 
```
for ((i=1; i<=10; i++)); do curl http://traffic-example.default.192.168.38.240.sslip.io; done
welcome to  v1  app
welcome to  v2  app
welcome to  v2  app
welcome to  v1  app
welcome to  v1  app
welcome to  v1  app
welcome to  v1  app
welcome to  v2  app
welcome to  v1  app
welcome to  v1  app
```
再把流量转到 新版本之前 做一次验证  避免服务异常。

 提前验证 Revision
 创建一个新的版本 v3. revision-v3.yaml

```
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: traffic-example
  namespace: default
spec:
  template:
    metadata:
      name: traffic-example-v3
    spec:
      containers:
      - image: registry.cn-hangzhou.aliyuncs.com/knative-sample/rest-api-go:v1
        env:
          - name: RESOURCE
            value: v2
        readinessProbe:
          httpGet:
            path: /
  traffic:
  - tag: v1
    revisionName: traffic-example-v1
    percent: 80
  - tag: v2
    revisionName: traffic-example-v2
    percent: 20
  - tag: latest
    latestRevision: true
    percent: 0
```

部署v3 版本
![image](https://user-images.githubusercontent.com/4131679/190893918-c7b93ae8-152c-475d-b394-a4cb711391d8.png)
查看一下 revision 情况
```
kubectl get revision -l "serving.knative.dev/service=traffic-example"
NAME                 CONFIG NAME       K8S SERVICE NAME   GENERATION   READY   REASON   ACTUAL REPLICAS   DESIRED REPLICAS
traffic-example-v1   traffic-example                      1            True             0                 0
traffic-example-v2   traffic-example                      2            True             0                 0
traffic-example-v3   traffic-example                      3            True             0                 0
```
测试 
![image](https://user-images.githubusercontent.com/4131679/190893942-3d9937e5-5a0b-44a7-87f6-c5f41f41e123.png)
结果 无论怎么测试 不会输出 v3   因为配置文件中没有定义v3流量转发
查看 service的部署详情
```
kubectl get ksvc traffic-example -o yaml
 
 
status:
  address:
    url: http://traffic-example.default.svc.cluster.local
  conditions:
  - lastTransitionTime: "2022-04-21T08:42:28Z"
    status: "True"
    type: ConfigurationsReady
  - lastTransitionTime: "2022-04-21T08:42:28Z"
    status: "True"
    type: Ready
  - lastTransitionTime: "2022-04-21T08:42:28Z"
    status: "True"
    type: RoutesReady
  latestCreatedRevisionName: traffic-example-v3
  latestReadyRevisionName: traffic-example-v3
  observedGeneration: 3
  traffic:
  - latestRevision: false
    percent: 80
    revisionName: traffic-example-v1
    tag: v1
    url: http://v1-traffic-example.default.192.168.38.240.sslip.io
  - latestRevision: false
    percent: 20
    revisionName: traffic-example-v2
    tag: v2
    url: http://v2-traffic-example.default.192.168.38.240.sslip.io
  - latestRevision: true
    percent: 0
    revisionName: traffic-example-v3
    tag: latest
    url: http://latest-traffic-example.default.192.168.38.240.sslip.io
  url: http://traffic-example.default.192.168.38.240.sslip.io
```
每一个 Revision 都有一个自己的 URL，所以只需要基于 v3 Revision 的 URL 发起请求就能开始测试了。 
```
curl http://latest-traffic-example.default.192.168.38.240.sslip.io
Welcome to the v2 app!
```

测试 v3 如果没问题的话 就把流量转发到v3 版本
revision-v3-2.yaml
```
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: traffic-example
  namespace: default
spec:
  template:
    metadata:
      name: traffic-example-v3
    spec:
      containers:
      - image: registry.akulaku.com/insurance/traffic-example
        ports:
            - name: http1
              containerPort: 3333
        env:
          - name: RESOURCE
            value: v3
        readinessProbe:
          httpGet:
            path: /
  traffic:
  - tag: v1
    revisionName: traffic-example-v1
    percent: 80
  - tag: v2
    revisionName: traffic-example-v2
    percent: 10
  - tag: v3
    revisionName: traffic-example-v3
    percent: 10
  - tag: latest
    latestRevision: true
    percent: 0
```
部署 revision-v3-2.yaml
![image](https://user-images.githubusercontent.com/4131679/190893996-ffc684fd-0981-472a-80e1-4930a5065ca5.png)
查看 revision
![image](https://user-images.githubusercontent.com/4131679/190894004-f02e97d0-03a3-442b-be9d-e575d4ce1951.png)
测试结果 可以看到基本是8:1:1
```
for ((i=1; i<=10; i++)); do curl http://traffic-example.default.192.168.38.240.sslip.io; done
welcome to  v1  app
welcome to  v1  app
welcome to  v1  app
welcome to  v2  app
welcome to  v3  app
welcome to  v1  app
welcome to  v1  app
welcome to  v1  app
welcome to  v1  app
welcome to  v1  app
```

版本回滚
Knative Service 的 Revision 是不能修改的，每次 Service Spec 的更新创建的 Revision 都会保留在 kube-apiserver 中。如果应用发布到某个新版本发现有问题想要回滚到老版本的时候只需要指定相应的 Revision，然后把流量转发过去就行了。

## 小结\
Knative Service 的灰度、回滚都是基于流量的。Workload(Pod) 是根据过来的流量自动创建出来的。所以在 Knative Serving 模型中流量是核心驱动。这和传统的应用发布、灰度模型是有区别的。

假设有一个应用 app1 ，传统的做法首先是设置应用的实例个数( Kubernetes 体系中就是 Pod )，我们假设实例个数是 10 个。如果要进行灰度发布，那么传统的做法就是先发布一个 Pod，此时 v1 和 v2 的分布方式是：v1 的 Pod 9个，v2 的 Pod 1 个。如果要继续扩大灰度范围的话那就是 v2 的 Pod 数量变多，v1 的 Pod 数量变少，但总的 Pod 数量维持 10 个不变。

在 Knative Serving 模型中 Pod 数量永远都是根据流量自适应的，不需要提前指定。在灰度的时候只需要指定流量在不同版本之间的灰度比例即可。每一个 Revision 的实例数都是根据流量的大小自适应，不需要提前指定。

从上面的对比中可以发现 Knative Serving 模型是可以精准的控制灰度影响的范围的，保证只灰度一部分流量。而传统的模型中 Pod 灰度的比例并不能真实的代表流量的比例，是一个间接的灰度

































