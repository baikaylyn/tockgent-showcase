<p align="center">
  <img src="assets/icon_1024.png" width="128" alt="TockGent 图标">
</p>

<h1 align="center">TockGent</h1>

<p align="center">本机每日签到助手：多个平台、多个账号的登录态集中管理，每天自动查状态、领奖励、失败补签。</p>

<p align="center">
  <img alt="platform" src="https://img.shields.io/badge/platform-macOS%2010.13%2B-lightgrey">
  <img alt="version" src="https://img.shields.io/badge/version-1.9.7-blue">
  <img alt="license" src="https://img.shields.io/badge/license-Proprietary-red">
</p>

> 本仓库仅用于产品展示与问题反馈，**不包含源代码**（闭源软件）。

---

## 是什么

TockGent 是一个跑在本机的桌面工具，把多个平台的日常签到集中到一块面板里：添加一次账号，之后每天自动检查状态、领取奖励，失败的自动补签。所有数据只留在本机，不上传。

## 支持的平台

| 平台 | 登录方式 | 每日奖励 |
|---|---|---|
| WorkBuddy 国内版 | 短信验证码 | 每日签到与连签奖励 |
| WorkBuddy AI 国际版 | 浏览器授权登录 | 按档期的签到与活跃奖励 |
| Trae CN | 复用本机客户端登录态 | 每日签到与积分 |
| 豆包工作 | 浏览器登录或 Cookie | 每日额度与连签奖励 |

## 功能

**一块面板看完**
- 顶部三张数据卡：总积分、今日新增、账号与已签数量
- 账号表里每个账号都有今日状态、总积分、今日到账与最早过期提醒
- 右侧是操作区与运行日志，失败原因直接可见

**外观**
- 四套主题：深空、极简、磨砂、液态玻璃；深空与极简适合截图、投屏
- 无边框圆角窗口，可拖动、可缩放，不占 Dock
- 账号可拖拽排序、可起备注名，备注名只影响显示

**自动化**
- 每天多个时间点自动检查，已完成的账号跳过，失败的自动补跑
- 奖励次日发放的平台，会按余额日变化推算当日到账，避免一直显示为空

## 界面

| 主界面 | 四套主题 |
|---|---|
| ![主界面](screenshots/tockgent-1.9.png) | ![主题](screenshots/themes.png) |

![极简主题](screenshots/tockgent-solid.png)

> 以上均为实机应用窗口截图，账号列已打码，不含桌面与其他窗口。

## 系统要求

- macOS 10.13 及以上
- 安装包自带运行环境，无需另外安装 Python 或图形库

## 版本记录

见 [CHANGELOG.md](CHANGELOG.md)。

## 许可与反馈

见 [LICENSE](LICENSE)。这是专有软件，不是开源项目；功能建议与问题请通过 Issues 反馈。
