# Koreplay for fnOS

在飞牛 NAS 上导入自己的 TVBox 配置，用浏览器搜索、选集、看直播和续播。每个 fnOS 用户独立保存配置、收藏、播放记录和设置。

**[下载 v1.0.0 公开测试版](https://github.com/Gin0715/koreplay-fnos/releases/tag/v1.0.0)**　·　[所有版本](https://github.com/Gin0715/koreplay-fnos/releases)　·　[反馈问题](https://github.com/Gin0715/koreplay-fnos/issues)

> [!WARNING]
> v1.0.0 是未签名的 Pre-release，仅供本地调试。飞牛打包工具提示未签名包不应分发或发布。此版本未经 fnOS 真机安装或升级验证，系统可能拒绝安装。请勿用于生产环境或绕过设备安全检查。

## 选择安装包

在 NAS 系统信息中确认处理器架构。安装包声明的最低系统版本是 fnOS `1.2.12.02`，需要应用中心的 `nodejs_v22`。

| 设备架构 | 安装包 |
| --- | --- |
| x86（Intel 或 AMD） | [koreplay-1.0.0-x86.fpk](https://github.com/Gin0715/koreplay-fnos/releases/download/v1.0.0/koreplay-1.0.0-x86.fpk) |
| ARM | [koreplay-1.0.0-arm.fpk](https://github.com/Gin0715/koreplay-fnos/releases/download/v1.0.0/koreplay-1.0.0-arm.fpk) |

下载同一版本的 [SHA256SUMS](https://github.com/Gin0715/koreplay-fnos/releases/download/v1.0.0/SHA256SUMS)，核对文件名和 SHA-256。Windows 可在下载目录运行 `Get-FileHash .\koreplay-1.0.0-x86.fpk -Algorithm SHA256`，ARM 设备请替换文件名。校验和可以帮助发现下载损坏，不能代替开发者签名。

## 开始使用

1. 只在允许本地调试的测试设备上使用。已有数据请先停服并另行备份。
2. 在应用中心确认 Node.js 22 依赖可用，手动安装对应架构的 FPK。若签名校验未通过，请停止安装。
3. 启动后从 fnOS 桌面打开 Koreplay。在「配置管理」中输入配置地址，或粘贴、上传 TVBox JSON。
4. 点「接口」切换配置，点「站源」选择、分组或置顶站源。可以通过搜索找到节目，再选择线路和剧集。直播和弹幕取决于配置是否提供相应服务。

本版保留已适配的原生站源、JSON、XML 和部分 JavaScript、Node.js 站源。**不包含本地 JAR 宿主，不支持导入或运行本地 JAR 插件。** 仅依赖这些插件的站源可能不可用。

请只使用可信且有权使用的配置。部分配置会让 NAS 下载并执行第三方 Node.js 代码。应用不内置影视资源、直播订阅或第三方账号。反馈问题时请注明系统版本、设备架构和复现步骤，不要上传订阅链接、账号信息或包含凭据的日志。

## 使用许可

Koreplay for fnOS 为专有软件，仅供最终用户在自有 fnOS 设备上测试使用。未经许可请勿复制分发。第三方组件保留各自的许可和版权，详见[第三方声明](THIRD-PARTY-NOTICES.txt)。

本仓库只用于发布安装包、使用说明和第三方声明。GitHub 自动生成的 Source code 压缩包只含本仓库的公开文档，不含应用源码。请从 Releases 的 Assets 中下载 `.fpk`。
