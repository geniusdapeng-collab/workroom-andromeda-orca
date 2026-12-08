# 仙女座 ORCA

Workroom 系列的平台运营中枢。面向授权运营与运维团队，提供账号运营、支持工单、权限核查和运维变更治理。客户工作区与平台运维模块的权限各由服务端判定。

[English](README_EN.md) · [ORCA 方案](docs/ORCA-ANDROMEDA.md) · [Apache-2.0](LICENSE) · [源码基线](https://github.com/geniusdapeng-collab/workroom-andromeda/tree/d6c6fc5ad05a1df4354e3f60d70dc4971520f62b)

## 本地启动

1. 安装 `package.json` 指定的 Node.js 与 pnpm，准备独立的 PostgreSQL 实例。Docker Compose 环境可执行 `pnpm setup`，已有实例可以配置 `.env` 后执行 `pnpm db:migrate`。
2. 为首次开通设置 `WORKLOOM_ORCA_OWNER_PASSWORD`（12–128 字符，由终端进程注入），执行 `pnpm orca:owner <工作区识别码> <管理员邮箱> <工作区名称> [管理员手机号]`。开通后清除该变量。
3. 执行 `pnpm preview:all` 在本机启动 PC、移动 B 与客户前台，端口分别为 3520、3521、3522。桌面源码入口为 `pnpm app`。平台功能按实际装配和账号授权开放。

## ORCA 验证

在 Orca 打开本仓。工作树初始化仅安装锁定依赖。执行 `pnpm orca:verify` 验证整体类型、产品清单、平台模块隔离、账号运营权限和测试入口。每个需要运行服务的工作树使用独立端口与数据库实例。

首次启动只应用迁移。平台演示工单、审批与巡检数据属于隔离回归夹具。真实客户前台需配置工作区与可信身份入口。平台运维代码只在仙女座 ORCA 仓内维护。
