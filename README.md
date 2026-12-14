# yourrag-lzcapp

YourRAG 的**懒猫微服打包仓**。

- 源码 fork：https://github.com/itgo067/YourRAG （分支 `lazycat`）
- 镜像：`ghcr.io/itgo067/yourrag`，由 fork CI 在推 `v*` tag 时构建

## 四个服务

| 服务 | 镜像 | 说明 |
|---|---|---|
| `rag-app` | ghcr.io/itgo067/yourrag | 主应用（FastAPI + Next.js，端口 3000）**由此仓跟踪版本** |
| `db` | registry.lazycat.cloud/…/pgvector | 固定版本，不跟随 |
| `redis` | registry.lazycat.cloud/…/redis | 固定版本 |
| `pgbouncer` | registry.lazycat.cloud/…/pgbouncer | 固定版本 |

版本源只取 `rag-app`；其余三个是上游公共镜像，已经同步到懒猫仓并写死地址，不参与版本比对。

## 工作流

```
上游 YourRAG/YourRAG 发新版
    ↓ 手动 git merge（冲突在此暴露）
itgo067/YourRAG 分支 lazycat
    ↓ 打 tag vX.Y.Z → fork CI 构建镜像
ghcr.io/itgo067/yourrag:X.Y.Z
    ↓ 本仓 Action 按镜像版本源跟版
自动 bump → 打包 → 镜像复制到懒猫仓 → 提交审核
```

## 移植改动（fork 分支）

| 提交 | 内容 |
|---|---|
| feat(auth) | 懒猫登录路由与会话处理 |
| feat(backend) | 存储/嵌入/LLM 服务的部署适配 |
| feat(web) | 界面外壳、组件与服务端调整 |
| chore(build) | 容器构建与启动脚本、基础镜像可覆盖 |
| test | 关键词回退、模型列表与代理规则测试 |

## 必需 Secret

`LZC_API_TOKEN`，必须显式映射：

```yaml
secrets:
  LZC_API_TOKEN: ${{ secrets.LZC_API_TOKEN }}
```

## 注意

- 应用信息已过审，Action 不重复上传，故无 `application` 块
- manifest 只保留 release 分支（原文件里的 dev/embed 分支已剥离）
- fork 的 Dockerfile 已把基础镜像与包源改成可覆盖 ARG，CI 默认用官方源（国内本地构建可传 build-args 换回镜像站）
