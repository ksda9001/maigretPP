# maigretPP · Maigret 镜像/分支

[English](README.md) · 简体中文

[Maigret](https://github.com/soxoj/maigret) 的源码镜像/分支，收录该公开账号名匹配研究框架的 Python 源码、文档源文件及 MIT 许可证。用户名相同只是线索，不是身份或账号归属证据。

## 适用范围与限制

维护时请采用静态源码检查、合成数据或者本地样例。合法的账号审查应当针对本人账号或具有明确授权及适当合法依据的情形；遵守站点条款、隐私、访问控制和请求频率限制。收集的信息必须最小化，不得联系、曝光、追踪或建立无关人员的个人画像，不要将私人数据提交给第三方服务。

本仓库不代表独立维护上游 PyPI 发布版、第三方在线服务，也不证明任何特定站点可用。匹配可能误报，未发现结果也不能证明账号不存在。上游服务和站点支持随时间变化。

## 第一次维护检查（不涉及个人数据或联网调查）

1. 打开 [pyproject.toml](pyproject.toml)，确认源码声明的 Python 3.10+、Poetry 包管理以及上游命令入口。
2. 静态阅读 [maigret/](maigret/) 与 [tests/](tests/)，了解源码结构、测试范围。使用本地合成样例，不输入真实账号名。
3. 准备贡献时，先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)、[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) 与 [CHANGELOG.md](CHANGELOG.md)。
4. 如需测试，应采用受控、离线环境和虚构记录。预期结果是了解包结构及限制，而不是收集个人档案。本次文档更新没有运行程序或向任何站点发送查询。

## 仓库索引

| 路径 | 用途 |
| --- | --- |
| [pyproject.toml](pyproject.toml) | Python 包信息及依赖声明 |
| [maigret/](maigret/) | 上游 Python 包源码 |
| [tests/](tests/) | 上游测试源码 |
| [docs/source/development.rst](docs/source/development.rst) | 上游开发说明 |
| [CONTRIBUTING.md](CONTRIBUTING.md) | 贡献信息 |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | 社区准则 |
| [CHANGELOG.md](CHANGELOG.md) | 历史变更 |
| [LICENSE](LICENSE) | 原始 MIT 许可及署名 |

## 致谢和许可

原项目：[soxoj/maigret](https://github.com/soxoj/maigret)。保留上游作者归属和 [MIT 许可证](LICENSE)。历史上游文档仍可由原作者与仓库历史追溯；本地 README 不复述侵入性个人画像或访问控制规避的操作步骤。
