## 一. 开发方式
![image](https://user-images.githubusercontent.com/4131679/190895341-e4732d1b-f631-4897-a05c-a756a1a02f91.png)
## 二.  环境配置
### 2.1 开发环境 IDE vscode
### 2.2 安装插件 sftp 1.13.2
![image](https://user-images.githubusercontent.com/4131679/190895370-cb108139-2f30-4c82-baee-91512dbb7c04.png)
### 2.3 sftp.json 配置文件
![image](https://user-images.githubusercontent.com/4131679/190895381-07c07c41-5d74-4154-9ff1-6f242d827267.png)
### 2.4 查看是否连接上以及远端的dev的代码目录结构
![image](https://user-images.githubusercontent.com/4131679/190895390-19299a6d-1c15-4b71-a64f-99414be35c36.png)
### 2.5 文件保存的话会自动上传到dev  也可以手动同步本地代码到dev 环境
![image](https://user-images.githubusercontent.com/4131679/190895401-9827ae53-51d7-4273-93d9-0dbd560536ea.png)
### 2.6 登陆跳板机器  需要申请开通权限
![image](https://user-images.githubusercontent.com/4131679/190895413-dfa3c0b6-969a-4da3-9b7e-3cc6f3bf9e30.png)
### 2.7 进入自己的目录&启动自己的服务
cd /sftp/console-front & npm run dev  
 
![image](https://user-images.githubusercontent.com/4131679/190895441-350e57af-a1da-4433-9fee-3d67d798d8c3.png)
## 三  打包 & 部署
### 3.1 在项目目录下创建 Dockerfile 文件  以实际项目为准 
![image](https://user-images.githubusercontent.com/4131679/190895461-1511e3ef-920c-41ec-a140-fdcc13ac360c.png)
* 自定义构建镜像的时候基于Dockerfile来构建。
* FROM nginx 命令的意思该镜像是基于 [registry.akulaku.com/base/nginx]() 镜像而构建的。
* COPY dist/ /usr/share/nginx/html/ 命令的意思是将项目根目录下dist文件夹下的所有文件复制到镜像中 /usr/share/nginx/html/ 目录下。
* COPY nginx.conf /etc/nginx/conf.d/ 命令的意思是将nginx.conf 复制到 etc/nginx/conf.d/ 目录下，

### 3.2 创建并配置 nginx.conf   以实际项目为准 
![image](https://user-images.githubusercontent.com/4131679/190895484-4f646597-1a85-4149-828d-dde7eb89c7f1.png)

### 3.3 项目打包  执行 npm run build:test
![image](https://user-images.githubusercontent.com/4131679/190895501-5b8640bd-cc19-4f0c-a26f-398036b631fb.png)
![image](https://user-images.githubusercontent.com/4131679/190895507-b1f6a347-6654-492b-b03f-19c7ac83e86b.png)
### 3.4 再dev上打好镜像 并测试 能否跑通
docker build -t console-front-02 .  -t 为给镜像命名
![image](https://user-images.githubusercontent.com/4131679/190895521-0a18989a-d7af-40e4-bd19-528b80cbf05b.png)
docker run -p 3000:80 -d --name console console-front-02   -d 以后台的方式启动
![image](https://user-images.githubusercontent.com/4131679/190895535-3a2f2f61-0736-4b00-98a9-b1979264ff52.png)
查看正在运行的容器
![image](https://user-images.githubusercontent.com/4131679/190895545-a7cf0474-f628-4d6c-85e6-4d59791d8725.png)
通过 ip 地址访问  如下图 正常

### 3.5 打tag 并且往 docker 仓库中push

1.docker build -t console-front-02 .
2.docker tag console-front-02:latest registry.local.harbor/console-front-02:v2
3.docker push registry.local.harbor/aperd-console-front-02:v2     
![image](https://user-images.githubusercontent.com/4131679/190895582-ec1a25bd-35b0-40a0-9966-6ddc741caf9a.png)
### 3.6 在Rancher 上部署
![image](https://user-images.githubusercontent.com/4131679/190895590-248aa6f0-d8db-42c2-bdb8-b4e5421bfb7b.png)
   点击 Deploy

![image](https://user-images.githubusercontent.com/4131679/190895599-9d33d915-0e1b-4889-9c2d-1ae5ad4339ed.png)

![image](https://user-images.githubusercontent.com/4131679/190895607-2d7dbed4-2b06-49e9-bdf3-1d32cb34c208.png)
![image](https://user-images.githubusercontent.com/4131679/190895610-836425ab-74a1-410a-bd5d-0433b9a09ad2.png)
![image](https://user-images.githubusercontent.com/4131679/190895617-c02b48fa-d7f5-4725-950b-158184dd088b.png)
![image](https://user-images.githubusercontent.com/4131679/190895620-7405af41-468f-4939-a559-89687f723ee4.png)
复制 ip 地址。在浏览器中访问
