# 在 AWS ECS Fargate 上部署 Hermes 并连接 ChatGPT Plus (Codex)

本指南总结了如何利用 `ecsctl` 工具在 AWS ECS Fargate 环境中高效部署 Hermes Agent，并将其后端桥接到你的 ChatGPT Plus 订阅。

## 1. 使用 `ecsctl` 快速部署
`ecsctl` 是一个简化 ECS 部署的工具，它提供了一个专门针对 Hermes Agent 的模板：
*   **部署简便**：使用 `ecsctl apply -f minimal.yaml` 即可一键完成。它会自动处理任务定义、服务创建以及网络配置。
*   **成本优化**：默认支持 `FARGATE_SPOT`，可比标准 Fargate 节省约 70% 的算力成本。
*   **功能预设**：预配置了 Web 控制面板（9119 端口）和兼容 OpenAI 的 API 接口（8642 端口）。

## 2. 使用 ChatGPT Plus (Codex) 作为后端
你不需要为 Hermes 支付额外的 API Token 费用，可以直接利用现有的 ChatGPT Plus 订阅：
*   **原生支持**：Hermes 内置了 `openai-codex` Provider。
*   **绑定方式**：部署后在容器内运行 `hermes model`，选择 `OpenAI Codex` 并通过 `chatgpt.com/activate` 输入设备码即可完成 OAuth 绑定。

## 3. 进阶方案：跨 task 持久化登录态（Fargate 专属方案）

> ⚠️ **Fargate 与本地 / EC2 Docker 的关键差异**
>
> Fargate 是 serverless container 运行时，**没有用户可访问的宿主机**——
> 你既无法 SSH 进底层 VM，也不能在 task definition 里写 host bind mount。
> 因此本地 Docker 常见的 `-v ~/.codex:/root/.codex:ro` 方案**在 Fargate 上不适用**。
>
> 但 Fargate **支持** EFS、EBS、容器间共享卷等多种持久化方式——
> 只是**不支持** host bind mount。下面给出三种真正能在 Fargate 上跑通的等价方案。

Hermes 启动时会自动检测 `~/.codex/auth.json`。我们的目标是让这个文件在 task
重启后还在、刷新后立刻在所有 task 间同步。

### 方案 A：Secrets Manager + 启动时写文件（最简单，推荐试用）

```yaml
# ecsctl service.yaml 节选
spec:
  secrets:
    CODEX_AUTH_JSON: arn:aws:secretsmanager:us-east-1:ACCOUNT:secret:hermes-codex-auth::
  command:
    - sh
    - -c
    - |
      mkdir -p /root/.codex
      printf '%s' "$CODEX_AUTH_JSON" > /root/.codex/auth.json
      exec hermes start
```

- **优点**：原生 AWS、IAM 控制粒度细、CloudTrail 审计、不引入 EFS 复杂度。
- **缺点**：token 自动刷新后**不会自动写回 Secrets Manager**——下次 task
  重启会从旧 secret 重新读，需要手动重新刷新或写脚本同步。

### 方案 B：EFS 共享卷（最贴近原文"宿主机共享"的精神）

跨 task 持久化 + 自动同步，token 刷新立即对所有 task 生效：

```yaml
# task definition 片段（ecsctl service.yaml 可能需要透传到原生字段）
volumes:
  - name: codex-auth
    efsVolumeConfiguration:
      fileSystemId: fs-xxxxxxxx
      rootDirectory: /codex-auth
      transitEncryption: ENABLED
containerDefinitions:
  - name: hermes
    mountPoints:
      - sourceVolume: codex-auth
        containerPath: /root/.codex
        readOnly: false
```

- **优点**：
    * **自动继承**：所有 hermes task 挂同一个 EFS，token 状态全局一致。
    * **无缝刷新**：一个 task 内 hermes 自动刷新 token 写回 EFS 后，
      其他 task **立刻**看到新 token，无需重启。
    * 跨 region 也可以通过 EFS replication 复用。
- **缺点**：
    * EFS 月租 + NAT 数据传输费用（小文件 ~$0.30-1/月，但还是开销）。
    * VPC + Security Group + EFS access point 多一层配置。
    * **第一次 `codex login` 怎么做**：临时启一个 EC2 / Cloud9 / 在本机
      用 EFS mount helper 挂载这个 EFS，跑 `codex login`，文件就落到
      EFS 上；之后所有 Fargate task 启动即继承。

### 方案 C：Init container 从 Secrets Manager 写入共享卷

如果不想引入 EFS 又想 sidecar 模式干净：

```yaml
volumes:
  - name: shared-auth        # ECS 内部共享卷，不绑 host
containerDefinitions:
  - name: auth-init          # 先跑，完成即退出
    essential: false
    image: amazon/aws-cli
    command:
      - sh
      - -c
      - aws secretsmanager get-secret-value --secret-id hermes-codex-auth
          --query SecretString --output text > /shared/auth.json
    mountPoints:
      - sourceVolume: shared-auth
        containerPath: /shared
  - name: hermes
    dependsOn:
      - containerName: auth-init
        condition: SUCCESS
    mountPoints:
      - sourceVolume: shared-auth
        containerPath: /root/.codex
```

- **优点**：sidecar 模式干净，不依赖 EFS。
- **缺点**：跟方案 A 一样不持久化刷新——task 重启会从 Secrets Manager 拉旧值。

### 三个方案怎么选

| 你的需求 | 选 |
|---|---|
| 只是单 task 跑着玩、能容忍偶尔手动刷 token | **A** |
| 多 task 并行 / 想要 token 刷新立即全局生效 | **B** |
| 已经有 Secrets Manager workflow、不想上 EFS | **A 或 C** |

### 关于"为什么不能 host bind mount"的简短说明

如果你之前用过 EC2 上的 Docker，可能会习惯 `-v /host/path:/container/path`
这种写法把宿主机目录挂到容器里。这是 Docker daemon 直接访问宿主机
filesystem 的能力。

而 Fargate 的设计哲学就是把底层 VM 完全藏起来——你看到的"环境"就只是
container 本身：

- 没有 SSH 入口到底层 host
- task definition 里 `volumes` 字段只支持 `efsVolumeConfiguration` /
  `fsxWindowsFileServerVolumeConfiguration` / `dockerVolumeConfiguration`
  （后者在 Fargate 上其实是 ephemeral）/ EBS（2024+）
- **没有** `host` 类型的 volume source

这也是 Fargate 跟 EC2 launch type 在心智模型上最大的差别——EC2 launch
type 你能 SSH 进去看宿主机；Fargate 不能。本指南后续操作都建立在
"宿主机不存在"的前提上。

---
*Created by Joseph & Hermes Agent*
