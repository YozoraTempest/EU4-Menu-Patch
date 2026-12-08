# 构建与发布

## 环境

- Windows x64
- Visual Studio 2022，安装 MSVC C++ x64 工具链和 Windows SDK
- PowerShell 7（`pwsh`）
- Git for Windows（`git`、`sh`、`awk`、`sha256sum`）
- 发布时需要 GitHub CLI（`gh`）

脚本通过 Visual Studio Installer 的 `vswhere` 查找工具链，支持 Build Tools、Community、Professional 和 Enterprise。构建和自动检查无需安装游戏或 Python 调查依赖。

## 本机构建

在仓库根目录运行：

```sh
sh ./tools/ci.sh
```

打包要求源码已提交、工作区干净。完整流程依次编译、运行加载保护检查、生成成品包、检查 ZIP，再验证错误产物会被拒绝。

单独执行构建或保护检查时，仍可使用已有入口：

```sh
pwsh -NoProfile -File ./tools/build.ps1
pwsh -NoProfile -File ./tools/test-guards.ps1
pwsh -NoProfile -File ./tools/package.ps1
```

| 文件 | 用途 |
| --- | --- |
| `build/eu4_menu_patch.dll` | 发布补丁 |
| `build/menu_patch_probe.dll` | 研究副本补丁，额外限制加载路径 |
| `build/build-info.json` | 提交、版本、构建输入和 DLL 哈希 |
| `build/automated-validation.json` | 加载保护检查结果及被检查的 DLL 哈希 |
| `build/package-info.json` | 成品名称、提交和 ZIP 哈希 |
| `build/*.log`、`*.pdb`、`*.map` | 构建日志与调试信息 |

研究副本的允许路径由 `src/eu4_menu_patch.cpp` 中的 `isolated_exe` 指定。CI 只检查路径不符时拒绝加载，不需要该目录存在。

## 成品

版本唯一来源为根目录 `VERSION`，DLL 日志、Windows 文件属性和玩家说明在构建、打包时自动生成。

`dist/` 输出：

```text
EU4MenuPatch-1.37.5-v<版本>-experimental.zip
SHA256SUMS.txt
```

成品 ZIP 只有 `plugins` 中的 DLL、安装说明和许可证。源码通过 GitHub 的 Source code 下载；日志和符号放在 Actions 构建产物中。仓库 `downloads/` 的历史文件保留，后续成品不再提交到 Git。

## GitHub Actions

三个工作流都使用 `windows-2022` 和 `sh -e {0}`，调用相同的本机脚本。

| 工作流 | 触发 | 行为 |
| --- | --- | --- |
| CI | 向 `main` 推送或提交面向 `main` 的 PR | 构建、检查和打包；产物保留 14 天 |
| Nightly | Actions 页面手动运行 | 构建 `main` 的指定提交并发布预发布；产物保留 30 天 |
| Release | 推送 `v*` 标签，或在 Actions 页面手动选择已有标签 | 校验标签、`main` 历史与版本说明，构建并发布实验版；产物保留 30 天 |

Nightly 的 `commit` 留空时使用当前 `main`；填写时只接受属于 `main` 历史的 7–40 位提交 SHA。Nightly 标签包含北京时间日期和提交短哈希，例如 `v0.1.2-nightly-20261005-a1b2c3d`。

版本发布标签为 `v<VERSION>-experimental`。准备发布时，在 `main` 更新 `VERSION` 和 `CHANGELOG.md`，检查通过后推送与版本一致的标签，或在 Actions 页面手动选择已有标签。发布工作流会校验标签对应提交属于 `main` 历史，并且 `CHANGELOG.md` 包含该版本说明。当前两个发布渠道都标记为 Pre-release，不设置为 Latest。

发布先检查标签、版本和提交，再创建草稿、上传 ZIP 与校验文件，核对 GitHub 资产摘要后公开。重跑完整发布会跳过；未完成的草稿可以继续上传，已公开资产不覆盖。发布工作流使用内置 `GITHUB_TOKEN` 的 `contents: write` 权限；普通 CI 只有读取权限。

本机测试 Nightly 打包和发布预检查：

```sh
sh ./tools/ci.sh --channel Nightly --date 20261005
sh ./tools/publish-release.sh --channel Nightly --date 20261005 --check-only
```

去掉 `--check-only` 会上传并公开发布，需要已登录 `gh` 且有仓库写入权限。

## 检查范围

自动检查验证错误进程名、研究副本路径和不兼容的游戏布局是否被拒绝；布局检查覆盖无关修改、新增节、关键代码冲突、虚表指针、内存权限及越界地址。构建与测试记录、ZIP 文件清单、内容和 SHA-256 必须一致，回归检查会主动改动产物以确认校验器拒绝错误记录。

`game_runtime_verified` 固定记录为 `false`。CI 无法验证返回菜单、Steam 会话退出、迷你地图界面和战役同步；当前构建不继承旧候选版的游戏测试结论，也不验证 MEIOU 模组组合。

## 版本校验

EXE SHA-256 只记录到日志。加载前检查 Windows x64 PE 布局、菜单挂钩、原生函数代码、前端虚表指针及全局地址的内存权限；允许不重叠的新增节和无关修改。创建挂钩后、写入前再次检查。

`build/executable_check.exe <eu4.exe>` 可映射本机 EXE 做同样的只读检查，不执行游戏入口。安装脚本使用该检查器，不限定 `VERSION.dll` 的哈希；需要已有支持 `plugins` 的加载器。

适配其他游戏版本需要重新核对原生入口。
