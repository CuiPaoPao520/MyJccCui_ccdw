# 铲铲大王：小崔自制版

横屏自走棋 + 植物防线玩法的 Android 项目，独立构建仓库。

## 出包方式
`lawn-project.zip` 推送到 main 会自动触发 `.github/workflows/build-lawn-shovel.yml`：
云端读取项目包 → Flutter/Dart 编译 → 固定签名 → 回传 `apk/草坪铲铲-植物防线.apk`
与 `apk/版本与签名信息.txt`、`apk/lawn-build-log.txt`。

## 目录
- `lawn-project.zip`：完整项目源码包（lib/main.dart、pubspec.yaml、图标、说明、兑换码.html）
- `.github/workflows/build-lawn-shovel.yml`：唯一构建工作流
- `signing/keystore.base64.txt`：固定签名密钥（保证每次构建指纹一致、可直接覆盖升级）
- `横屏版说明.txt`：版本与玩法说明
- `兑换码.html`：离线兑换码生成器
- `apk/`：构建产物（由工作流写入）

本仓库不包含任何访问令牌。
