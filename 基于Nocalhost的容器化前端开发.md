## 一. 什么是 Nocalhost?
 Nocalhost 是一款开源的基于 IDE 的云原生应用开发工具：

 直接在 Kubernetes 集群中构建、测试和调试应用程序

 提供易于使用的 IDE 插件（支持 VS Code 和 JetBrains），即使在 Kubernetes 集群中进行开发和调试，Nocalhost 也能保持和本地开发一样的开发体验

 使用即时文件同步进行开发： 即时将您的代码更改同步到远端容器，而无需重建映像或重新启动容器。

![image](https://user-images.githubusercontent.com/4131679/190895740-b63a3a50-d1d8-4b3f-b4a8-a1320b51d910.png)
## 二. 在vscode 中安装 nocalhost插件
![image](https://user-images.githubusercontent.com/4131679/190895756-549ab209-3678-4459-b42c-cbfb0054e536.png)
点击扩展，搜索nocalhost  点击 install 安装  安装完以后会出现 图标
![image](https://user-images.githubusercontent.com/4131679/190895764-366e50aa-7e1d-44b2-a7ab-5b0f965c9744.png)
## 三 .申请Kubeconfig 文件

集群通过Kubeconfig建立连接，需要找运维开通，开通以后将配置文件放置于 ～/.kube/config 或者任何目录都可以
nocalhost 默认加载 ～/.kube/config 的配置文件

![image](https://user-images.githubusercontent.com/4131679/190895789-5fb9d2de-6656-4401-8e2f-dbae4dce86a3.png)
![image](https://user-images.githubusercontent.com/4131679/190895794-78a2a786-e595-421a-bd77-6362e2427551.png)
## 四. 开发&调试
4.1 开发
4.1.1 添加集群
![image](https://user-images.githubusercontent.com/4131679/190895830-8e1121de-9fd4-49e3-adcb-ab00f1547317.png)
点击 Add Cluster 进入
![image](https://user-images.githubusercontent.com/4131679/190895839-227185bf-b61b-42ee-8eba-3e3251a090f0.png)


