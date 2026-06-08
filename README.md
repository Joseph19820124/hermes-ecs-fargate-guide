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

## 3. 进阶方案：宿主机与容器共享登录态（最佳实践）
如果你在 VM 上跑 Docker，可以使用“共享卷挂载”的方式实现全自动化登录态同步：
*   **原理**：Hermes 启动时会自动检测 `~/.codex/auth.json` 文件。
*   **实现方式**：
    1. 在宿主机 VM 上通过 `codex login` 完成登录。
    2. 在启动 Hermes Docker 容器时，挂载该凭据目录：
       ```bash
       -v ~/.codex:/root/.codex:ro
       ```
*   **优势**：
    * **自动继承**：容器内的 Hermes 会直接继承宿主机的登录状态。
    * **无缝刷新**：当 Token 过期时，只需在宿主机重新登录一次，由于是文件共享，容器无需重启即可自动恢复。

## 4. 替代方案：在 VM + Docker 上跑（EC2 / GCE / 本地）

如果你不一定非要用 Fargate，**一个普通的 Linux VM + 本地 Docker 是更简单的选择**。
这种场景下，第 3 节描述的 host bind mount 方案**完全适用**——因为 VM 给你
真实可登陆的 Linux 宿主，跟你本机跑 Docker 没区别。

适用于：

- 单 VM 个人 demo / 长跑
- 想要"VM 上 `codex login` 一次、容器自动继承"的最简体验
- 不想引入 Secrets Manager / EFS 这类额外服务

不适用于：

- 多个 VM 共享同一份订阅凭证（用 Secret Manager 中转更合适）
- VM 频繁销毁重建（凭证会随之丢失）
- 多实例 fleet 编排（应该走 Fargate / k8s 路线，参考第 3 节）

### 4.1 完整可粘贴命令序列

以 GCE Ubuntu VM 为例（EC2 / 本地几乎相同）：

```bash
# === 在 VM 上 ===

# 1. 装 Docker
sudo apt-get update && sudo apt-get install -y docker.io
sudo usermod -aG docker $USER
newgrp docker

# 2. 装 codex CLI（按官方/npm 等方式）
npm install -g @openai/codex   # 或其他官方推荐安装方式

# 3. 登录 ChatGPT Plus —— headless VM 用 device code flow
codex login --device
# → 终端打印 URL + code
# → 在手机/笔记本浏览器打开 URL、粘贴 code、完成认证
# → 验证完成后 ~/.codex/auth.json 自动生成

# 4. 立刻收紧权限
chmod 700 ~/.codex
chmod 600 ~/.codex/auth.json

# 5. 跑 Hermes 容器，rw mount auth 目录
docker run -d \
  --name hermes \
  --restart unless-stopped \
  -p 9119:9119 \
  -p 8642:8642 \
  -v $HOME/.codex:/root/.codex \
  ghcr.io/openabdev/openab:beta

# 6. 验证
docker logs hermes | head -20
curl http://localhost:9119/
```

### 4.2 必须注意的 4 个细节

#### ① 挂载要 read-write，不能 `:ro`

```bash
# ❌ 第 3 节示例的 :ro，长跑场景会出问题
-v ~/.codex:/root/.codex:ro

# ✅ 这样才能让 token 自动刷新落地
-v ~/.codex:/root/.codex
```

原因：access_token 默认 1 小时过期。Hermes 会用 refresh_token 换新的并
**写回 auth.json**。如果挂成 `:ro`，刷新失败，1 小时后容器开始 401。
rw mount 后，刷新的新 token 同步写回 VM filesystem——下次 host 上你跑
`codex` 也直接拿到新 token，**这才是"无缝刷新"该有的语义**。

#### ② Headless VM 上 `codex login` 用 device code flow

VM 通常无桌面 / 无浏览器，default OAuth flow 会卡住。两条路：

- **首选**：`codex login --device` —— 打印 URL + code，你在自己设备上完成认证
- **次选**：SSH port forwarding 把 codex 的本地回调端口映射到你笔记本，
  在笔记本上开浏览器完成 PKCE flow

#### ③ UID 匹配（Docker bind mount 经典坑）

VM 上你是 uid 1000，Hermes 容器内若是 root（uid 0），容器写回 auth.json
后文件 ownership 变 `root:root`——你 host 上再跑 `codex` 时反而**读不到
自己的文件**。三种解法：

| 方案 | 怎么做 |
|---|---|
| **全程 root**（最简单） | `sudo -i` 然后 `codex login` + `docker run` 都用 root |
| **容器内匹配 host uid** | `docker run --user $(id -u):$(id -g) -e HOME=/home/hermes -v $HOME/.codex:/home/hermes/.codex ...` |
| **host 上建匹配容器的 user** | 看 Hermes Dockerfile 里 USER 是谁，host 上 `useradd -u <相同 uid>` |

#### ④ 收紧权限

```bash
chmod 700 ~/.codex
chmod 600 ~/.codex/auth.json
```

VM default umask 通常 022 → 新文件 644 可被同 VM 其他 user 读。auth.json
等于 ChatGPT 账号凭证，**任何能 ssh 进 VM 的人拿到就能假冒你**。

### 4.3 与 Fargate 方案的对照

| 维度 | Fargate / serverless（第 1-3 节） | VM + Docker（本节） |
|---|---|---|
| 适合 | 生产 fleet、多实例、要 IAM 控制 | 个人 demo、单 VM 长跑 |
| 凭证持久化 | Secrets Manager / EFS | VM filesystem |
| Token 自动刷新闭环 | EFS 方案 ✅ / Secrets Manager 方案需手动写回 | ✅（rw bind mount 天然完成） |
| 复杂度 | 中-高 | 极低 |
| 月成本 | Fargate Spot ~$3-5（10 个分身）+ EFS/SM 微费 | VM 月租（GCE e2-small ~$15/月，可关机省） |
| VM 销毁后 | 凭证保留在 Secrets Manager / EFS | **凭证丢失，需重新登录** |
| 多实例共享凭证 | ✅ | ❌ |

→ **选 Fargate 之前先问自己**：你真的需要 serverless 吗？多数个人项目，
一个 GCE / EC2 VM + Docker + bind mount **更简单、更便宜、更易调试**。

### 4.4 为什么这个方案在 Fargate 上不成立

如果你想从这一节回头改 Fargate task definition 用同样的 bind mount，**不行**——
Fargate 的设计哲学是把宿主 VM 完全隐藏：

- 没有 SSH 入口让你跑 `codex login` 在 host 上
- task definition 的 `volumes` 字段没有 `host` 类型的 source
- 只接受 `efsVolumeConfiguration` / `fsxWindowsFileServerVolumeConfiguration` /
  EBS（2024+）/ 容器间共享卷（inter-container）

所以"VM + Docker 上能做的最简方案"和"Fargate 上能做的方案"在心智模型上
是两件事。本节的方案**只适用于真实可登陆的 VM 宿主**（EC2、GCE、Compute
Engine、本地 Linux/macOS/WSL）。

---
*Created by Joseph & Hermes Agent*
