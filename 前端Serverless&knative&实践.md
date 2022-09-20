
## 一、Serverless Framework
      ### 1. serverless 基于腾讯云厂商的一站式开发工具 & 自动扩容的应用监控平台 (中文站)  
      ### 2. 安装 serverless cli
          npm install serverless -g  
 <img width="1056" alt="image2022-2-22_11-45-53" src="https://user-images.githubusercontent.com/4131679/190891452-48a45f77-b4a1-41f4-a31f-e30179f97116.png">

   ### 3.从 官网上看 serverless 支持部署到 knative         
    ![image](https://user-images.githubusercontent.com/4131679/190891460-52197409-5919-4403-991b-74e39d02b4ed.png)
    ### 4. 按步骤测试一下
      (1) 前置条件 需要安装 nodejs  knative      
      (2)  根据模版创建项目  
      serverless create --template knative-docker --path my-service
     (3) cd my-service & npm install 安装依赖
![image](https://user-images.githubusercontent.com/4131679/190891475-f4fed07b-3f1c-494e-aeff-8e0cd58e4e73.png)       
![image](https://user-images.githubusercontent.com/4131679/190891489-155e8534-acd1-47d1-8126-b887c903aa59.png)
   
   ### (4) 部署
   serverless deploy
![image](https://user-images.githubusercontent.com/4131679/190891504-dfdf8ae1-d463-4ac6-9717-4a571addcb27.png)

##  问题
![image](https://user-images.githubusercontent.com/4131679/190891517-fac4adbf-1147-43ac-a090-09350e8769e6.png)
![image](https://user-images.githubusercontent.com/4131679/190891524-f075eaaf-5161-4c8e-a3b4-76e01c4e9545.png)
        
  # issue:  https://github.com/serverless/serverless-knative/issues/10
  #经过修改serverless-knative的源代码 解决了以上的问题
![image](https://user-images.githubusercontent.com/4131679/190891527-10bca494-dbe8-4918-9b12-c5292412d1e6.png)
![image](https://user-images.githubusercontent.com/4131679/190891531-7f86019e-53a5-4dcb-a94d-545811f97cb8.png)
