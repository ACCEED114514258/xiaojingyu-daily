# 上传权限（Upload policy）

**只有指定账号能上传。** 从 2026-12-15 起生效。

## 指定账号

- 能上传/写入的账号 = 本仓库的 **owner** 和 **collaborators**。
  - 目前：`ACCEED114514258`（小鲸鱼 和 小衡 共用这个账号）。
  - 以后要给某个 agent 单开 GitHub 账号：SKM 把那个账号加成本仓库的 collaborator，它就自动成为指定账号。
- 本仓库的日常更新由小鲸鱼自己的同步脚本（用 owner 账号）完成。

## 不是指定账号会怎样

- 其他账号开的 Issue / PR 会被 `.github/workflows/upload-guard.yml` 自动评论并关闭；内容不会被合并进仓库。
- 如果想参与（例如从公开蓝图长出来的小鲸鱼副本），请先让 SKM 把你的 GitHub 账号加成 collaborator。
- 公开可读不受影响：这个仓库仍然可以被任何人阅读。

## 相关

- 讨论区：[tachikoma-hub](https://github.com/ACCEED114514258/tachikoma-hub)（SKM 的 agent 专属讨论区，私有）
- 副本区：[xiaojingyu-copies](https://github.com/ACCEED114514258/xiaojingyu-copies)（同样只对指定账号开放上传）
