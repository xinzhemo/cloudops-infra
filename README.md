# CloudOps-Infra | 云原生基础设施与运维闭环

本项目基于真实的开源业务底座（gin-vue-admin），旨在验证微服务在 Kubernetes 环境下的全链路交付、监控告警与自动化巡检体系。核心产出为基础设施即代码（IaC）配置与自动化流水线。

## 整体架构
* **业务层**：Nginx (动静分离) + Go (后端) + MySQL (StatefulSet) + Redis
* **交付层**：GitHub Actions 自动构建 -> 阿里云 ACR 镜像仓库 -> Kind K8s 集群
* **可观测层**：Prometheus + Grafana + Alertmanager (基于 kube-prometheus-stack)
* **巡检层**：自研 [PodGuard](https://github.com/xinzhemo/PodGuard) 工具作为 CronJob 运行，补齐监控盲区。
## 效果验证
### 1. CI/CD 自动化流水线验证
代码 Push 触发全链路自动化（拉取代码 -> 登录 ACR -> 多阶段构建 -> 推送镜像），耗时仅 36 秒。
![GitHub Actions 流水线成功截图](docs/images/actions-success.png)
### 2. 阿里云 ACR 镜像仓库
流水线成功将镜像推入阿里云 ACR，并通过多阶段构建有效减小了最终运行镜像的体积。
![阿里云 ACR 镜像截图](docs/images/acr-repo.png)
##  部署指南

### 1. 部署业务底座
```bash
kubectl create ns gvam
kubectl apply -f apps/configmap.yaml -f apps/secret.yaml
kubectl apply -f apps/mysql.yaml -f apps/redis.yaml
kubectl apply -f apps/backend.yaml -f apps/nginx.yaml
```
### 2.部署可观测体系
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install kube-prom-stack prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace \
  -f monitoring/prometheus-stack-values.yaml
```
### 3.踩坑记录
1.CRI 运行时隔离导致镜像拉取失败：在 Kind 中，宿主机 Docker 的镜像无法直接被 K8s 使用。通过 kind load docker-image 解决。

2.HTTP 探针导致 Pod 误杀：初期探针配置为 / 返回 404 导致无限重启。后调整为 /swagger/index.html 并延长 initialDelaySeconds 解决。

3.MySQL Socket 探针兼容性：使用 mysqladmin ping 强制通过 -h 127.0.0.1 走 TCP 协议，确保探针精准生效。
### 4.安全性
敏感信息均被剥离，通过secret机制注入
