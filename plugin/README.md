# 邮件 DSH 插件

独立安装包为 `@starpickerr/dsh-email`，适配官方 DSH Desktop 0.2.2-rc.5，支持 Apple 芯片的 Mac 与 Windows x64。在 DSH 的插件设置添加 IMAP 邮箱、设置授权码和文件夹，并按邮箱开启或停用对话读取。

凭据仅由 DSH 凭据服务管理，连接设置只供本机账号使用。模型工具通过 DSH 工具权限启用或限制。启用 Alcor 时可在简报中使用同一已配置来源，现有配置和已选范围沿用原来的连接身份。

在 DSH「添加插件」输入 `@starpickerr/dsh-email`。包管理器会选用本机平台组件，无需更改更新源。 已装 `@alcor/mail` 的用户请保留原 Profile，先停用旧包（不必卸载），再添加新包。

独立 MCP 服务的用法见本仓根 README。构建插件时将 Alcor 产品仓克隆到相邻的 `Alcor/` 目录，使用 CI 固定的共享代码版本。创建 Python 3.12 虚拟环境 `.venv`，用 `pip install --require-hashes -r requirements.lock` 安装依赖，再安装 `PyInstaller==6.22.3`。在 `plugin/` 运行 `npm ci` 和 `npm pack`。发布包自带冻结后的 MCP 服务。
