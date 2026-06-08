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

---
*Created by Joseph & Hermes Agent*
