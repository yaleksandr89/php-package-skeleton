# 创建软件包

<!-- skeleton-only:start -->
选择一种创建方式及一种初始化模式。出现错误即停止；push 前确认 remote。使用其他分支时协调 GitHub、Git 和 `--branch`：初始化工具不会重命名 Git 分支。

## Local-first（首选）

下载 [master ZIP](https://github.com/yaleksandr89/php-package-skeleton/archive/refs/heads/master.zip)，解压到新目录并命名为 `my-library`。不要 Fork：新包应有独立历史。从父目录执行以下命令。初始化工具无需 `.git`，但准备 Git 索引可便于审查修改。不要在原模板内执行。

```bash
cd my-library && git init -b master && git add -- .
```

## GitHub-first

在[模板页面](https://github.com/yaleksandr89/php-package-skeleton/generate)选择 Use this template → Create a new repository，指定所有者、名称 `my-library` 和可见性，关闭 Include all branches。克隆新仓库本身；工作区应干净，本例默认分支为 `master`。

```bash
git clone -o github git@github.com:example-owner/my-library.git &&
cd my-library &&
git status &&
git branch --show-current
```

```bash
git switch -c chore/initialize-package
```

## 初始化

将所有示例的 `example-owner` 和 `my-library` 替换为实际所有者和仓库名，填写英文描述。在新根目录、安装依赖之前执行。先查看帮助和预览（不写入），再单独应用。Composer 名称和命名空间自动推导，可用 `--package`、`--namespace`、`--display`、`--branch` 覆盖。无参数交互模式仅在输入 `yes` 后写入。部分写入失败时检查报告的文件，不要重试。不调用 Git、Composer 或网络。

```bash
php tools/initialize.php --help
php tools/initialize.php \
  --owner=example-owner \
  --repo=my-library \
  --description="My independent PHP library."
```

```bash
php tools/initialize.php \
  --owner=example-owner \
  --repo=my-library \
  --description="My independent PHP library." \
  --apply
```

仅在不使用预览/应用模式时选择此交互方式。

```bash
php tools/initialize.php
```

## 初始化之后

出现 `Initialization applied.` 后检查 diff。工具已替换标识符、移除旧封面链接和模板 CI job；四个文件本身仍保留。仅在派生包中删除它们，勿修改原模板。更改所有者时检查作者、许可证署名和资助，不得冒用他人的资助链接。

```bash
git diff --stat
git diff --check
git diff
```

```bash
git rm -- \
  tools/initialize.php \
  tools/test-initializer.php \
  tools/initialization-map.json \
  docs/assets/php-package-skeleton-readme-cover.png
```

使用 PHP 8.5 更新 lockfile 并运行完整检查。PHP-CS-Fixer 关于较新 PHP 版本的警告不能代替兼容性 CI。检查通过后审查整个暂存 diff。实际库发布前替换 Example、测试和 consumer smoke，调整元数据、六种语言、安全策略和封面。

```bash
php -v
composer update --prefer-dist && composer check && git diff --check
```

```bash
git add -u
git diff --cached --stat
git diff --cached --check
git diff --cached
```

## 首次提交与推送

Local-first：在 GitHub 创建不含 README、.gitignore 或 LICENSE 的空仓库，连接已确认的 remote 并推送首次签名提交。GitHub-first：remote 已存在，推送分支并向 master 发起 PR，CI 通过后合并并检查 master。不要改写 GitHub 初始提交。不要发布模板或临时 smoke 包。

### Local-first

创建空仓库后，在首次 push 前设置可用的 General、Actions 和 Security；之后验证 CI 和 rulesets。

```bash
git commit -S -m "feat: инициализировать PHP-пакет"
git remote add github git@github.com:example-owner/my-library.git
git remote -v
```

```bash
git push -u github master
```

### GitHub-first

```bash
git commit -S -m "feat: инициализировать PHP-пакет"
git remote -v
```

```bash
git push -u github chore/initialize-package
```
<!-- skeleton-only:end -->

## GitHub 设置与首次 CI

GitHub Template Repository 复制文件，不复制仓库设置、rulesets、Actions 权限、Advanced Security、topics、Social preview、secrets 或 variables。按下表配置新仓库，具体取决于套餐、可见性和权限。不要转移密钥。先配置 General、Actions 和 Security；首次 CI 通过后添加默认分支 rulesets（使用实际检查名称）。

### General

| 设置 | 值 |
| --- | --- |
| Issues / Discussions | ON |
| Sponsorships | ON (已配置资助时) |
| Preserve this repository / Enable release immutability | ON |
| Wikis / Projects | OFF |
| Allow merge commits / Automatically delete head branches | ON |
| Allow squash merging / Allow rebase merging / Allow auto-merge | OFF |
| Template repository | OFF (派生包); ON (仅模板) |
| Topics / Social preview | 按项目设置 |

### Actions → General

| 设置 | 值 |
| --- | --- |
| Allow OWNER, and select non-OWNER, actions and reusable workflows | ON |
| Allow actions created by GitHub / Allow actions by Marketplace verified creators | OFF |
| Require actions to be pinned to a full-length commit SHA | ON |
| Check, workflow run, status, artifact and log retention | 90 days |
| Require approval for all external contributors | ON |
| Read repository contents and packages permissions | ON |
| Allow GitHub Actions to create and approve pull requests | OFF |

Allow or block specified actions and reusable workflows (当前 CI):

```text
actions/checkout@*,
shivammathur/setup-php@*
```

### Rulesets

在 Settings → Rulesets 选择 New branch ruleset 保护默认分支；若使用发布标签，选择 New tag ruleset 保护 `v*`。Actions 中选择包含实际所有者名称的选项；以下值适用于当前 CI，而非任意新增 actions。

| 设置 | 保护默认分支 | Protect release tags |
| --- | --- | --- |
| Enforcement status | Active | Active |
| Bypass list | 空 | 空 |
| Target | Default branch | `v*` |
| Restrict creations / updates | OFF / OFF | OFF / ON |
| Restrict deletions / Block force pushes | ON / ON | ON / ON |
| Require signed commits | ON | — |
| Require a pull request before merging | ON | — |
| Required approvals (单一维护者) | 0 | — |
| Allowed merge methods | Merge | — |
| Require status checks to pass | 实际成功的 checks | — |
| Require branches to be up to date before merging | ON | — |
| Require extra approval for unattributed changes / linear history / merge queue / code owner review | OFF | — |

对于当前 CI，从成功的 GitHub Actions 运行中选择以下 checks。模板另需两个 `Template initialization` checks；派生包不需要。标签选择 Add target → Include by pattern → `v*`。

```text
ubuntu-latest / PHP 8.3 / Fresh dependencies
ubuntu-latest / PHP 8.4 / Fresh dependencies
ubuntu-latest / PHP 8.5 / Fresh dependencies
ubuntu-latest / PHP 8.6 / Fresh dependencies
windows-latest / PHP 8.3 / Fresh dependencies
windows-latest / PHP 8.4 / Fresh dependencies
windows-latest / PHP 8.5 / Fresh dependencies
windows-latest / PHP 8.6 / Fresh dependencies
Linux / PHP 8.5 / Locked dependencies
Linux / PHP 8.3 / Consumer install
```

### Advanced Security

| 设置 | 值 |
| --- | --- |
| Private vulnerability reporting / Dependency graph / Dependabot alerts | ON |
| Secret Protection / Push protection | ON |
| Automatic dependency submission | Disabled |
| Dependabot security updates / Grouped security updates / Malware alerts | OFF |
| AI Scan for repositories / AI Scan for pull requests / Scan for AI applications | OFF |
| Copilot Autofix / Agentic autofix | OFF |
| CodeQL analysis / Dependabot version updates | 未配置 |
| Check runs failure threshold | High or higher / Only errors |

配置 Actions 后执行 Actions → CI → Run workflow，同时验证 PR 和默认分支 push 的 CI。派生包应有 10 个 jobs（8 fresh、1 locked、1 consumer）；模板另有 2 个 Template initialization。不要要求不存在的 jobs。Tags 和 Releases 由所有者决定；正式发布使用指向已验证 SHA 的签名 annotated tag 和不可变 Release。不要发布临时 smoke 包。

[开发](development.md) · [README](README.md)
