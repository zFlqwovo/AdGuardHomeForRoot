# 开发与打包

[← 返回文档目录](../index.md)

面向开发者的说明。普通用户请从[文档目录](../index.md)开始阅读。

## 目录结构

```text
.
├── src/                  # 模块源码（打包时映射到 ZIP 根目录）
│   ├── bin/              # AdGuardHome.yaml 与其它运行所需文件
│   ├── scripts/          # tool.sh / iptables.sh / inotify.sh / debug.sh / base.sh
│   ├── webroot/          # 模块管理页 (Web UI)
│   ├── customize.sh      # 安装脚本（升级时强制保留配置，先撤规则再停核心）
│   ├── service.sh        # 开机启动
│   ├── action.sh         # root 管理器 action 按钮
│   ├── uninstall.sh      # 卸载脚本（先停核心/撤规则，再删除数据）
│   ├── settings.conf     # 模块配置
│   ├── module.prop       # 模块信息
│   └── META-INF/         # 安装器
├── docs/                 # 用户文档（index.md 为索引，zh/ 与 en/ 分别为中英文）
├── cache/                # build.sh 打包缓存（已被 .gitignore 忽略）
├── output/               # build.sh 打包产物
├── build/                # pack.sh 打包缓存与输出（已被 .gitignore 忽略）
├── build.sh              # 本 fork 的发布脚本（会额外下载 FAK-DNS.txt）
├── pack.sh               # 上游的通用打包脚本（不下载 FAK-DNS）
├── version.json          # arm64 版本与更新信息
└── version-armv7.json    # armv7 版本与更新信息（供 pack.sh 使用）
```

## 本地打包

本 fork 的发布脚本是 `build.sh`：

```shell
./build.sh
```

它会：

1. 下载 FAK-DNS 规则到 `src/bin/data/FAK-DNS.txt`；
2. 下载最新 AdGuardHome（arm64）；
3. 打包 `output/AdGuardHomeForRoot_arm64.zip`；
4. 生成 `output/checksums.txt`。

需要 `curl`、`tar`、`zip`。注意 `src/bin/data/FAK-DNS.txt` 是构建产物，不会提交到仓库。

`pack.sh` 用于 Linux / macOS / CI：下载并缓存最新版 AdGuardHome，与 `src/` 一起打包成模块 ZIP。

需要 `curl` 或 `wget`、`tar`，以及 `zip`、`7z`/`7za`、`python3` 三者之一：

```shell
./pack.sh          # 打包 arm64 + armv7
./pack.sh arm64    # 仅打包 arm64
./pack.sh armv7    # 仅打包 armv7
```

运行脚本后会自动完成：

1. 创建 `build` 目录（如果尚未存在）。
2. 下载并缓存最新版本的 AdGuardHome（仅在 `build` 目录中未找到缓存时执行下载）。
3. 将 AdGuardHome 与 `src/` 的内容打包成 ZIP（输出至 `build/AdGuardHomeForRoot_<arch>.zip`）。

产物 ZIP 的结构与 `src/` 一致，AdGuardHome 二进制位于 `bin/AdGuardHome`。脚本具有缓存机制：如果 `build` 目录中已存在 AdGuardHome 的缓存版本，则不会重复下载，从而节省时间和带宽。

`pack.sh` **不会**下载 FAK-DNS.txt；产物里的 AGH 会因 `upstream_dns_file` 缺失而启动失败。除非你手动把 FAK-DNS 放进 `src/bin/data/`，否则请用 `build.sh`。

> 维护提示：在 `settings.conf` 中新增键时，请同时在 `scripts/base.sh` 的 `setting_default` 列表里加一行，
> 这样老用户升级后会自动补上默认值。

## CI 与发版

本 fork 的自动发版是 [`update.yml`](../../.github/workflows/update.yml)：

1. 每天 23:00 UTC（北京时间 07:00）检查 FAK-DNS 的 SHA256 是否变化；
2. 有变化（或手动 `workflow_dispatch`）时：`versionCode + 1`、`version=YYYYMMDD`；
3. 调用 `build.sh` 构建，提交 `.upstream_hash` / `module.prop` / `version.json`；
4. 创建形如 `20261023_v146` 的 Release，附 arm64 zip 与 `checksums.txt`。

推送形如 `YYYYMMDD` 的 tag 会触发上游的 [`pack.yml`](../../.github/workflows/pack.yml)，该 workflow 只负责发版：

1. 校验 tag 必须为 8 位日期（`YYYYMMDD`）
2. 调用 `pack.sh all` 打包两个架构
3. 创建 GitHub Release，附件为 `build/` 下的两个 ZIP

workflow 也可手动触发，此时只验证打包、不产出可下载文件。Actions 页面不上传构建产物，可安装的模块包只从 Releases 获取，本地自测请用 `pack.sh`。`pack.yml` 不是本 fork 的发布路径。

发版前请同步更新以下文件：

- `version.json`：arm64 更新源，`versionCode` 递增，`version` 使用 `YYYYMMDD`
- `version-armv7.json`：armv7 更新源，版本字段与 `version.json` 保持一致
- `src/module.prop`：`version` 与 `versionCode`；`pack.sh` 打包 armv7 时会自动把 `updateJson` 指向 `version-armv7.json`

## 提交规范

仓库使用 [Conventional Commits](https://www.conventionalcommits.org/)，常用前缀：`feat`、`fix`、`docs`、`chore`、`ci`、`refactor`。
