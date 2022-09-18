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
4.1.1 添加集群\
![image](https://user-images.githubusercontent.com/4131679/190895830-8e1121de-9fd4-49e3-adcb-ab00f1547317.png)
点击 Add Cluster 进入\
![image](https://user-images.githubusercontent.com/4131679/190895839-227185bf-b61b-42ee-8eba-3e3251a090f0.png)
## 五.部署及配置相关
### 5.1 部署
  目前前端的定位是 容器只作为开发机使用，所以在开发容器中 开发完以后， 比如说部署到测试环境或者线上环境的话，

  走的方式 跟现有的保持一致，即测试环境用 jenkins 发布即可(后续可能也会改成持续发布平台)

  生产环境的话 直接走持续发布平台即可 跟现有的方式保持一致

### 5.2 nocalhost 配置文件
点击下面的小图标 打开容器的配置文件
![image](https://user-images.githubusercontent.com/4131679/190895917-859229ed-d70b-4ee5-8681-9a8b2abdd8d0.png)
```
# This is the runtime configuration which stored in the memory. Modifications
# to the development configuration will take effect the next time you enter
# the DevMode, but any modification will not be persisted.
#
# If you want to persist the configuration, you can create a configuration
# file named config.yaml in the root directory of your project under the
# folder .nocalhost (/.nocalhost/config.yaml). It will become part of your
# project, you can easily share configuration with other developers, or
# develop on any other devices
#
# Tips: You can paste the configuration follow into
# /Users/yangxiaolong/workspace/aperd-console-front/.nocalhost/config.yaml
#
# In addition, if you want to config multi service in same config.yaml, or use
# the Server-version of Nocalhost, you can also configure under the definition
# of the application, such as:
# https://github.com/nocalhost/bookinfo/blob/main/.nocalhost/config.yaml
#
name: aperd-console-front
serviceType: deployment
containers:
  - name: aperd-console-front
    dev:
      gitUrl: git@git.silvrr.com:fund/aperd-console-front.git 在进入开发的时候，如果本地还没有源码，可以选择从 git 克隆到本地，用的就是这个地址
      image: nocalhost-docker.pkg.coding.net/nocalhost/dev-images/node:14 // 开发镜像
      shell: "" 默认即可 'zsh|bash|sh'
      workDir: /home/nocalhost-dev  容器中项目放置的目录
      storageClass: "" // 存储类 默认即可
      resources: null // 配置cpu 内存相关的资源
      # 容器中持久化存储的配置
      persistentVolumeDirs:
        - path: /home/nocalhost-dev
          capacity: 10Gi
      command: // 当hotReload 为true 时  修改完代码会触发 commd run  另外当
         run:
          - ./run.sh
        debug: []
      debug: null
      hotReload: true // 热更新 主要用在服务端程序中。目前 vscode 插件 暂不支持
      // 同步模式的配置
      sync:
        type: send
        filePattern:
          - .
        ignoreFilePattern:
          - .git
          - .github
          - .vscode
          - node_modules
      env: [] // 配置一些环境变量
      portForward: [] // 配置端口转发
 
上面配置的原因是
   同步模式的原因是 同步的代码的时候 不同步 node_modules 等文件，相关的依赖在 容器中手动安装一下
   容器中持久化存储的配置 的原因是 容器重启后，避免依赖还得重新安装一次，配置持久化存以后 进入开发模式以后就可以直接启动服务了 跟本地开发基本一致了
```

![image](https://user-images.githubusercontent.com/4131679/190895930-8a483d17-068f-4b2d-9707-fa88b788cf7d.png)
鼠标右击，可以执行编辑 mainfest  端口转发  容器日志查看 重启 pod  打开远端控制台等操作
### 总结下就是:  

   1. nocalhost 进入开发模式的时候 把本地的开发镜像替换掉远程容器里面的镜像

   2.用替换掉的镜像启动新的pod 并替换旧的 pod

   3. 用sideCar 容器对文件进行实时的同步

