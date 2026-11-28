# 创建软件包

<!-- skeleton-only:start -->
## Local-first（首选）

从 GitHub 下载默认分支的 ZIP，解压到新的空目录。不要 Fork：未来的软件包应具有独立历史。开发和安装依赖之前运行初始化工具。

## GitHub-first

在模板页面选择 Use this template → Create a new repository，然后克隆新仓库。确保工作区干净；安装依赖之前初始化。新仓库具有独立身份和历史。

## 初始化

初始化工具要求 GitHub 所有者、仓库名、Composer 名称、命名空间、显示名称、英文描述及默认分支。默认预览计划，仅在明确确认后写入。不调用 Git、Composer 或网络。使用干净副本；写入失败时检查列出的变更文件，不要在部分结果上重试。

```bash
php tools/initialize.php
```

## 初始化之后

检查 diff。在约定的 Git 变更中移除一次性初始化工具及其测试、模板 CI 检查、旧封面和剩余模板设置说明。用 PHP 8.5 更新 lockfile 并执行检查。在公开发布前用实际 API 替换示例，并调整元数据、六种语言文档、安全策略及封面。

更改所有者时，请检查作者、许可证署名与资助设置。不得将原所有者的资助链接自动分配给其他所有者。
<!-- skeleton-only:end -->

```bash
composer update --prefer-dist
composer check
```

## GitHub 与首次 CI

<!-- skeleton-only:start -->
Local-first：所有者以 master（或约定分支）初始化 Git，创建签名提交及不含 README/许可证的空 GitHub 仓库，添加已确认的 remote 并 push。GitHub-first 使用新仓库的 checkout。设置不会自动继承：按可用性启用 Issues、Discussions、Private vulnerability reporting、dependency graph、push protection；Actions 仅有读取权限，只允许实际使用且固定 SHA 的 actions。首次 push 检查通过后保护默认分支：Require signed commits、Require a pull request before merging、Require status checks to pass、Require branches to be up to date before merging；单人维护者要求零个审批。验证 PR 及手动 CI。仅模板启用 Template repository。单独设置 Social preview。不要发布模板或 smoke 包。
<!-- skeleton-only:end -->

[开发](development.md) · [README](README.md)
