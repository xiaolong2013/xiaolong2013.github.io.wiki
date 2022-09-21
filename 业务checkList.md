## 域名配置 (基于knative配置) 跟之前的方式不同  以下为测试环境的案例
### 1.配置 创建 ClusterDomainClaim 

```
apiVersion: networking.internal.knative.dev/v1alpha1
kind: ClusterDomainClaim
metadata:
  name: test-ins-bff.pelindungmu.com
spec:
  namespace: ins-bff-test
```
### 2. 配置 创建  DomainMapping
```
apiVersion: serving.knative.dev/v1alpha1
kind: DomainMapping
metadata:
  name: test-ins-bff.pelindungmu.com
  namespace: ins-bff-test
spec:
  ref:
    name: ins-bff-test
    kind: Service
    apiVersion: serving.knative.dev/v1
```
3. 把域名指向 istio-ingressgateway external-ip
![image](https://user-images.githubusercontent.com/4131679/190895098-d0897b63-4a08-4ca7-a9e4-3421f1966df7.png)
## 三. 配置健康检查
1. ins-bff 提供了一个默认的接口 提供心跳检测 
## 四. 集群容器监控 & 应用程序收集
1.  要解决容器拉起/销毁时报警的问题
2.  容器监控：暴露服务端口 + knative metrics 指标
3. 日志收集： 日志格式 json 日志路径 日志格式 服务器ip 配置 扁鹊和grafana 报警规则 





