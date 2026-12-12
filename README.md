# 铲铲大王：小崔自制版

横屏自走棋 × 植物防线玩法的 Android 单机项目，独立构建仓库。
当前版本 **v7.5.0** ｜ Flutter 3.24.5 ｜ 单文件 Dart（`lib/main.dart`，约 3.2 万行）｜ 无后端、无第三方包。

> **拿到仓库链接想复现？直接看 [`复现文档.md`](复现文档.md)，四种路径一步步照做即可。**

## 文档导航

| 文档 | 内容 |
|---|---|
| [`复现文档.md`](复现文档.md) | **下载项目并复现的完整步骤**：装现成 APK / 拿源码 / Fork 跑云构建 / 本地 Flutter 编译，含校验命令、验收清单与排错 |
| [`项目完整说明.md`](项目完整说明.md) | 玩法、系统、数值、84 株卡池、四品质羁绊、界面层级、构建与签名链路的完整说明 |
| `横屏版说明.txt` | 从第 1 轮到本轮的全部迭代清单与验收要点 |
| `apk/版本与签名信息.txt` | 版本、构建号、证书 SHA-256、v1/v2/v3 签名结果 |
| `apk/lawn-build-log.txt` | 本次云端构建的完整日志 |

## 四种复现路径速览

1. **只装 App**：`apk/草坪铲铲-植物防线.apk` → 下载 → 手机安装（2 分钟）
2. **看源码**：下载 `lawn-project.zip`（工作流唯一输入）或 `git clone` 本仓库
3. **完整复现构建（推荐）**：Fork → 打开 Actions 写权限 → `Run workflow` → 约 10 分钟后在自己仓库的 `apk/` 取产物
4. **本地编译**：Flutter 3.24.5 + `flutter create` 生成骨架 + 覆盖源码 + `flutter build apk` + 固定密钥重签

详见 `复现文档.md` 的 C / D 两节。

## 出包链路（一句话）

`lawn-project.zip` 被 push 或手动 `workflow_dispatch` → `.github/workflows/build-lawn-shovel.yml` 读包 → Flutter 3.24.5 生成骨架并还原 `lib/main.dart` → 注入权限与图标 → `flutter build apk --release` → 剥离调试签名 → 固定密钥 v1/v2/v3 重签 → 指纹与版本号双重校验 → 回传 `apk/`。

签名指纹固定为 `4C2F605152CF8783A5E35DC579AFA3E66E31EC67F256D50A2E06310334C35E22`，可直接覆盖升级。

## 目录

- `lawn-project.zip`：最小可构建源码包（`lib/main.dart`、`pubspec.yaml`、`icons/`、说明、`兑换码.html`）
- `.github/workflows/build-lawn-shovel.yml`：唯一构建工作流
- `signing/keystore.base64.txt`：固定签名密钥（**自测用，勿用于上架**）
- `兑换码.html`：离线兑换码生成器
- `apk/`：构建产物（由工作流写入）

## 声明

- 本仓库不含任何访问令牌；工作流只使用 GitHub 自动提供的 `GITHUB_TOKEN`。
- 公开仓库中的签名密钥不具安全性，仅用于自测分发与「可覆盖升级」，切勿用于应用商店上架。
- 游戏内容、数值与美术均为自制练习项目，与任何商业产品无关。
