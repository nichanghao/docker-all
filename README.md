# docker-all

### 介绍

使用 docker 快速搭建各种中间件环境。

### 使用说明

#### 国内dokcer源配置

```json
{
    "registry-mirrors": [
        "https://docker.m.daocloud.io",
        "https://dockerhub.icu",
        "https://docker.anyhub.us.kg",
        "https://docker.1panel.live"
    ]
}
```

#### 使用命令

```shell
# 创建 docker 网络
docker network create -d bridge bridge_net
# 启动 redis
docker compose up -d redis
# 指定文件启动
docker compose -f compose-clickhouse.yaml up -d
# 删除容器
docker compose down
```

### 参与贡献

1. Fork 本仓库
2. 新建 Feat_xxx 分支
3. 提交代码
4. 新建 Pull Request

