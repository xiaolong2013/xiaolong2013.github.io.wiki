## 一. 安装 docker &  k8s
 ### 1.1 直接到 docker 官网下载 docker-desktop 

  https://www.docker.com/products/docker-desktop     

  下载完以后 启动起来
![image](https://user-images.githubusercontent.com/4131679/190893416-dd08e224-1cbb-4c3d-8f79-99eb49441880.png)
![image](https://user-images.githubusercontent.com/4131679/190893423-460a300d-3e8a-44d8-b7cc-fd7ce7474f97.png)
 (1) containers tab 下 放置已经存在的容器。 包括正在运行和停止运行的状态
 (2) images tab 下 放置 本地的镜像 和 远端的 镜像仓库及仓库里面的镜像
 
![image](https://user-images.githubusercontent.com/4131679/190893439-b7df22ce-7394-4484-ae85-8d70de319b87.png)
![image](https://user-images.githubusercontent.com/4131679/190893443-a8418caf-e397-4f24-860c-cdb6bd460e89.png)
### 1.2 docker 基本命令操作

 (1)  打镜像 
 在项目目录下创建 Dockerfile
 
![image](https://user-images.githubusercontent.com/4131679/190893455-c6870f88-65ed-443c-94ff-87a8b4cbf8b1.png)
![image](https://user-images.githubusercontent.com/4131679/190893458-9b903381-617b-479f-8c99-86cd21c46227.png)
![image](https://user-images.githubusercontent.com/4131679/190893466-dd6b8085-1a5c-488a-808c-18c254e14567.png)
![image](https://user-images.githubusercontent.com/4131679/190893469-81a5c3a0-9b63-4abb-96d7-3b8bf7dc66c0.png)
(2) 打给镜像打tag & 推送镜像到docker hub 仓库 
![image](https://user-images.githubusercontent.com/4131679/190893472-fe801703-f452-441c-96c5-d4d88aca94b8.png)
![image](https://user-images.githubusercontent.com/4131679/190893477-4d3173b2-ca96-4494-8a6e-041e80565d98.png)
 ### 1.3 开启 & 安装 k8s 集群
 (1).开启 k8s
 
![image](https://user-images.githubusercontent.com/4131679/190893487-50b193ca-102c-4fa3-98eb-f428bd7440d2.png)
 (2) 设置资源 因 k8s 占资源比较多  4c8g 
![image](https://user-images.githubusercontent.com/4131679/190893495-4f70c680-aa1d-4b4a-8612-9724da99ae74.png)
 (3) docker engine 因 hub 下载资源很慢 所有需要配置 镜像加速 
![image](https://user-images.githubusercontent.com/4131679/190893505-5636b11a-3ccb-482e-a27f-3a5d0dd1e63e.png)
## 二.  编写代码& 并基于k8s 运行
 ### 2.1 使用 koa 编写测试代码
 ```
const Koa = require('koa');
const app = new Koa();
 
// response
app.use(ctx => {
  ctx.body = 'Hello Koa';
});
 
app.listen(3000, function(){
    console.log('listen 3000 via http://localhost:3000'/);
});
 
 
myapp.yaml 文件
apiVersion: v1
kind: Service
metadata:
  name: ping
spec:
  type: NodePort
  ports:
    - port: 3000
  selector:
    app: myapp
---
apiVersion: apps/v1 # for versions before 1.9.0 use apps/v1beta2，after 1.9.0 use apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  selector:
    matchLabels:
      app: myapp
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - image: testdocker1498/test-docker:v3
          name: myapp
          resources:
            requests:
              memory: "256Mi"
              cpu: "200m"
            limits:
              memory: "512Mi"
              cpu: "500m"
          env:
            - name: PORT
              value: "3000"
          ports:
            - containerPort: 3000
              name: myapp
```
 执行 部署命令
 
![image](https://user-images.githubusercontent.com/4131679/190893542-5b45ab65-901f-42d7-9c70-06512dde9538.png)
 通过 curl 访问
![image](https://user-images.githubusercontent.com/4131679/190893553-dad1ce65-7b6b-4691-850f-59b7b8af2922.png)

## 三. 安装 istio
###  3.1 下载 istio
 curl -L https://istio.io/downloadIstio | sh -
 
![image](https://user-images.githubusercontent.com/4131679/190893569-a87c0d52-ad5b-46f1-a8a5-8d805b33b277.png)
进入istio 目录 & 安装 istio
 
![image](https://user-images.githubusercontent.com/4131679/190893580-af83c0f8-8155-44b4-a3d3-a59ebd31643e.png)
默认 Istio 不会开启 Sidecar 注入，这个需要手动开启。可以通过给命名空间 default 打上 label，让部署的 Pod 自动打开 Sidecar。
      kubectl label ns default istio-injection=enabled

 ### 3.2 部署应用 & 测试访问
 ```
 apiVersion: v1
kind: Service
metadata:
  name: myapp
spec:
  type: NodePort
  ports:
    - port: 3000
  selector:
    app: myapp
---
apiVersion: apps/v1 # for versions before 1.9.0 use apps/v1beta2，after 1.9.0 use apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  selector:
    matchLabels:
      app: myapp
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - image: testdocker1498/test-docker:v3
          name: myapp
          resources:
            requests:
              memory: "256Mi"
              cpu: "200m"
            limits:
              memory: "512Mi"
              cpu: "500m"
          env:
            - name: PORT
              value: "3000"
          ports:
            - containerPort: 3000
              name: myapp
```
 
![image](https://user-images.githubusercontent.com/4131679/190893600-782c3b0a-3d42-40c0-86ef-a0df87a97a2d.png)
![image](https://user-images.githubusercontent.com/4131679/190893606-cf8e8d0b-f98c-4f0a-bc52-ea247e2f432c.png)
访问正常

## 四. 安装 knative
  knative 主要包括 servering 和 eventing
### 4.1 用 kubectl 安装 

  (1) 安装 servering

   kubectl apply -f https://github.com/knative/serving/releases/download/knative-v1.2.0/serving-crds.yaml  

   kubectl apply -f https://github.com/knative/serving/releases/download/knative-v1.2.0/serving-core.yaml

   kubectl apply -f https://github.com/knative/net-istio/releases/download/knative-v1.2.0/net-istio.yaml

   查看external-ip 和 gateway

   kubectl --namespace istio-system get service istio-ingressgateway
![image](https://user-images.githubusercontent.com/4131679/190893635-dfa931b8-3f74-470f-acf7-a55e7966ca99.png)
![image](https://user-images.githubusercontent.com/4131679/190893640-afd5f0d4-99f5-4dca-805a-600c550d6ff1.png)
###  4.2 部署应用& 访问
 ```
 apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: myapp
  namespace: default
spec:
  template:
    metadata:
      name: myapp-v1
      annotations:
        autoscaling.knative.dev/minScale: "1"
    spec:
      containers:
        - image: testdocker1498/test-docker:v3
          ports:
            - name: http1
              containerPort: 3000
          env:
            - name: firstApp
              value: 'true'
```
##部署

  kubectl apply -f myapp.yaml 

  查看部署的服务及状态
  
![image](https://user-images.githubusercontent.com/4131679/190893672-acbc8401-7a06-4fe4-b9ff-087ccb6b159c.png)
 查看 gateway 及external-ip
![image](https://user-images.githubusercontent.com/4131679/190893679-e618c418-d9d8-4966-a942-091d081a77b1.png)
绑定 host 127.0.0.1 [myapp.default.example.com](http://myapp.default.example.com/)
curl http://myapp.default.example.com/
![image](https://user-images.githubusercontent.com/4131679/190893691-47db015a-091c-4649-8242-4f9d2bdd4259.png)








