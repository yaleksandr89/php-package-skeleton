# 开发

在仓库根目录运行命令。跟踪用 PHP 8.5 生成的 Composer lockfile。CI 在 PHP 8.3–8.6（Linux 和 Windows）分别解析最新兼容依赖。PHPStan 以 PHP 8.3 为目标。PHPUnit 12 和 13 共用测试集。

目前在 PHP 8.5 运行 PHP-CS-Fixer。开始新软件包或更新工具前，请在 https://cs.symfony.com/ 核实对最新稳定 PHP 的官方支持；兼容性验证后才迁移完整检查。不要使用 ignore-platform-reqs 或绕过格式化工具版本检查。

## 命令

```bash
composer install
composer test
composer analyse
composer cs:check
composer check
```

`composer cs:fix` 修改源文件；`composer coverage` 在 `.build/` 生成本地诊断且需要覆盖率驱动。其他命令检查项目；`composer update` 修改 lockfile 和 vendor。不要提交 vendor、.build 或秘密。不要向外部上传覆盖率。

替换示例 API 后，更新 CI 中的 consumer smoke test。如添加运行时依赖，请重新检查 consumer fixture 的仓库限制。

## 规则

PER-CS 3.1 + PSR-1、strict_types、英文标识符、有意义的 RU 后 EN 注释、原生类型、明确错误、与框架无关的核心。仅在实际需要时增加依赖和架构。编写确定性的行为、错误和回归测试。

[README](README.md) · [参与贡献](CONTRIBUTING.md)
