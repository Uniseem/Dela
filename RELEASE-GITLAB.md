# 发版

在[个人 GitLab](https://gitlab.anylocate.cc/anylocate/Dela/-/pipelines/new) 选择 `main`，设置 `RELEASE_TAG` 为本次版本标签。推送受保护的版本标签也会启动发版。使用同一提交构建。日常推送不发版。

## macOS

从 helper 作业下载 Linux 辅助程序放在 vendor/dela-helper。使用 Apple Silicon Mac 完成本机签名、公证和应用验证，包含 DMG、ZIP、blockmap 和 latest-mac.yml。打包、签名和公证均由维护者在自己的 Mac 上完成。

## 下载和发布

从同一条成功的 GitLab 流水线下载 `windows` 的作业归档。只取各归档中 `release-files/` 目录内的文件，核对版本、提交和架构。加入本机生成的 macOS 成品。将成品原样上传到同一标签的 GitHub Release 草稿，检查校验值后再发布。GitHub Actions 不构建发布包。

## 构建条件

- Windows 需要 Node.js 24 和 pnpm。
- 归档较大时，作业把成品按 48 MiB 分片保存到本项目 Generic Packages 的 ci-delivery/<作业 ID>。下载作业归档中的 parts.sha256，按序下载并校验各分片，连接后解开 tar.gz。小文件直接保留在作业归档里。
