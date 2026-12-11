[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextSecurity

**面向 HCC 的独立测试、质量核验和网络安全工作区。**

## 什么是 NextSecurity

NextSecurity 是 NextLife 的独立核验与安全模块，服务于所有 HCC 项目。它是 NextDeveloper 所指派测试及安全专员的规范工作区。人员、AI 和混合工作方在授权内执行功能、集成、回归、性能、无障碍和安全评估。目标是保护人员、权利、数据和系统可靠性，而不只是增加测试数量。

**状态：非公开的初始文档工作区；不代表已运行服务、自动扫描、生产访问、强制关口或通过安全验证。**

## 标准与项目结构

- 每个规范项目或模块 ID 使用一个根级目录。获授权的评估开始后再创建并登记，之后的所有评估修订沿用它。不要为每次测试创建新目录。
- 使用 [项目评估模板](templates/ASSESSMENT.md) 和 [核验标准](STANDARDS.md)。根 README 仅用于定义、标准和项目导航，不把多个项目记录合并成一份报告。
- 记录计划、经批准的测试边界、脱敏证据引用、发现、修复状态和准确的测试修订版。敏感证据仅可存放在另行批准的受限渠道，不能写入普通 Git 历史。
- 可运行测试、修复和产品特定配置属于该产品的独立仓库。NextSecurity 链接准确的被测制品与结果，不复制产品源码。
- NextRoadmap 管理分析和计划；NextDeveloper 负责协调与分工；NextSecurity 执行获授权的测试与安全评估；NextAudit 独立核验证据及冲突；NextLog 记录运行事件；NextMonitor 监控服务健康；NextResult 评估实际的人本效益。授权人员保留决策权。

## 工作流程

阅读 HCC 标准及 NextRoadmap 经过审查的项目分析。明确测试资产、权限、数据限制、独立审查人、基线、验收检查及风险。只有获得授权后才执行。记录制品的准确修订版、工具、结果、限制、发现和修复，并向 NextAudit 提供证据。重大且未解决的权利或安全风险阻止批准。不得自行批准，也不能在 AI 审查后自动发布。

## 项目工作区

尚未启动项目评估。新的授权评估使用模板为每个项目创建独立目录。

## 共同政策

[HCC 安全政策](https://github.com/human-centered-computing/.github/blob/main/SECURITY.md) · [工程标准](https://github.com/human-centered-computing/.github/blob/main/ENGINEERING-STANDARDS.md) · [NextRoadmap](https://github.com/human-centered-computing/nextroadmap) · [NextDeveloper](https://github.com/human-centered-computing/nextdeveloper).

以英语为准。拟公开的软件须按 HCC 的制品级许可审查执行，组织拥有的软件默认采用 AGPL-3.0。本文不表示已发布或授予许可。
