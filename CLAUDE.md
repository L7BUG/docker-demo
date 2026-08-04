# docker-demo

Docker Compose 配置演示仓库：集中管理各类中间件、基础设施与演示服务的本地编排配置。

## 常用命令

本仓库没有单一入口，每个子目录是一个独立的 Compose 项目，按需启动（以 `mysql` 为例，其他目录同理替换路径）：

```bash
# 启动服务（后台）
docker compose -f mysql/docker-compose.yml up -d

# 查看运行状态
docker compose -f mysql/docker-compose.yml ps

# 查看日志
docker compose -f mysql/docker-compose.yml logs -f

# 停止并移除容器（保留数据卷）
docker compose -f mysql/docker-compose.yml down
```

## 目录概览

| 分组 | 目录 |
|---|---|
| 存储 | `mysql` `postgres` `redis` `minio` `test-mysql` |
| 注册中心/配置 | `nacos` `nacos-standalone-mysql` `nacos-cluster-mysql` `dev/consul` `dev/eureka` `dev/nacos` |
| 消息/搜索 | `kafka+zookeeper` `rocket` `rocket-dashboard` `dev/kafka` `dev/pulsar` `elasticsearch` `es+kibana` `shardingsphere-proxy` |
| 微服务演示 | `one-coupon` `one-coupon-dns` `one-coupon-gateway` `one-coupon-java-app` |
| 开发环境 | `dev/`（java、kafka-ui、pulsar、postgres、redis、opensshd、aot-demo、app-log、bytebase 等） |
| 工具服务 | `alist` `bilibili-tool-pro` `bytebase` `sakura` `sonovel` `trilium` `webos` `rustfs` |

## 约定与注意事项

- **数据卷不入库**：`.*-data/`、`.*-logs/` 目录已被 `.gitignore` 忽略（如 `mysql/.mysql-data`），为本地持久化数据
- **端口映射各异**：多数服务映射到主机非标准端口以避免冲突（如 `one-coupon` 的 postgres 为 `15432:5432`），具体以各 compose 文件为准
- **镜像源**：部分镜像来自阿里云镜像仓库（`registry.cn-shenzhen.aliyuncs.com/public-image-l/...`），首次拉取需网络可达
- **本地构建较少**：仅 `image/` 与个别 dev 子目录含 Dockerfile，需构建时用 `docker compose build`
- **健康检查**：部分服务（如 one-coupon）配置了 `healthcheck`，可用 `docker compose ps` 观察就绪状态
