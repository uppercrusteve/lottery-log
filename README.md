# lottery-log

[![ci](https://github.com/uppercrusteve/lottery-log/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/uppercrusteve/lottery-log/actions/workflows/ci.yml)
[![pages](https://github.com/uppercrusteve/lottery-log/actions/workflows/pages.yml/badge.svg?branch=main)](https://github.com/uppercrusteve/lottery-log/actions/workflows/pages.yml)
[![license](https://img.shields.io/github/license/uppercrusteve/lottery-log)](./LICENSE)

**每天买过的彩票记一笔，开奖后按官方奖级核出中没中、中几等奖、多少钱。数据只存在你自己的私有 GitHub 仓库里，没有服务端，没有账号系统。**

## 立即开始

| 入口 | 链接 | 说明 |
| --- | --- | --- |
| **在线试用（推荐）** | **[打开 GitHub Pages 版](https://uppercrusteve.github.io/lottery-log/)** | 手机或电脑浏览器直接开，可添加到主屏幕。在线版仍需你**自备一个私有 GitHub 数据仓和一个 fine-grained PAT**（只给该仓 `Contents: Read and write`）：票单写入你自己的仓，token 只留本机 IndexedDB。自动抓开奖/赛果依赖你自己的 GitHub Actions（见下文「开奖抓取怎么跑」），页面本身不经过本项目服务器，也没有预置票单或开奖数据。 |
| **Android APK** | [下载 debug APK v0.1.0](https://github.com/uppercrusteve/lottery-log/releases/download/v0.1.0/lottery-log-debug.apk) | 未签名的 debug 包，安装时需允许未知来源；也可以按下文用 Capacitor 自己构建。不做 iOS（签名麻烦）。 |
| **GitHub 源码** | [uppercrusteve/lottery-log](https://github.com/uppercrusteve/lottery-log) | MIT，Vite + Capacitor；本地 `npm ci && npm run dev`。欢迎 Star / 开 Issue。 |

![lottery-log 在线版空状态实时截图：默认录入表单与“还没有记录”引导，不含用户数据](docs/screenshots/online-empty.png)

> 在线版空状态实时截图，不含用户数据：2026-12-22 用本机 Chrome 159 无头模式打开 GitHub Pages 线上地址，全新浏览器上下文、未填写凭据、无票单；完整页面（1440×1043）原样截取，无预置开奖号或演示票单。

覆盖**双色球**、**大乐透**和**竞彩足球/篮球**（胜平负、让球、比分、总进球、半全场、胜负、让分、大小分、单双）。竞彩按过关方式算注数和票面，任意一场没结算就整票挂着。

> **它只做记录和核对，不预测中奖号码，也不代购。** 在线版不会替你生成预置票单或“稳中”数据；没有开奖数据时显示待开奖，判定结果以彩票实物和官方公告为准。

## 它做什么

| 做 | 不做 |
| --- | --- |
| 记下你买的号、金额、倍数、追加 | 不代购、不预测、不给推荐号 |
| 记竞彩场次、玩法、盘口、赔率、过关方式 | 赔率只用来预填，结算认票面 |
| 每晚从福彩/体彩官方接口抓开奖与赛果 | 抓不到就写 `pending`，绝不猜号 |
| 按官方奖级表判中奖等级，按过关方式算注数 | 任一场未结算就不先给部分金额 |
| 按票面与开奖号染色对照，逐场标中/错/待 | 不做"附近开奖"之类的软文案 |

**判定结果仅供参考**，以彩票实物和官方公告为准。

## 怎么用自己的

### 1. 建一个私有数据仓

新建一个 **private** 仓库，比如 `你的名字/lottery-log-data`。空仓即可，App 会自己建目录。

### 2. 发一个 fine-grained PAT

只给这一个数据仓，权限只要 **Contents: Read and write**。别的都不要给。

在 App 右上角齿轮里填账号、仓库名、token。token 只存在本机 IndexedDB，不进任何网络请求的 URL（走 `Authorization` 头）。换机或怀疑泄露就点「清除凭据」，再回 GitHub 吊销重发。

### 3. 用

打开[在线版](https://uppercrusteve.github.io/lottery-log/)或手机装 APK；在右上角齿轮里填数据仓的 owner、仓库名和 fine-grained PAT，点「保存并校验」。没有配凭据时界面先走本机 IndexedDB，可离线记录，但不会同步到你自己的数据仓，也无法自动获得开奖数据。自动抓开奖数据需要你自己的 GitHub Actions（见下文）。

## 本地跑

```bash
npm ci
npm run dev      # 开发，默认 5173
npm test         # 单测
npm run build    # 产出 dist/
```

## 打 Android apk

先装 JDK 21 和 Android SDK（`platforms;android-35`、`build-tools;35.0.0`），然后：

```bash
npm run build
npx cap sync android
cd android
./gradlew assembleDebug        # Windows: gradlew.bat
# 产物在 android/app/build/outputs/apk/debug/app-debug.apk
```

**坑**：工作区路径里有中文时 AGP 解析 SDK 会挂（`文件名、目录名或卷标语法不正确`）。把工程复制到纯 ASCII 路径（如 `F:\ll-build`）再构建。另外 `android/local.properties` 里的 `sdk.dir` 用正斜杠，别用反斜杠。

## 开奖抓取怎么跑

官方接口没有 CORS 头，浏览器直连会被拦，所以抓取放 GitHub Actions（境外 IP，能直连）：

- `.github/workflows/fetch-draws.yml`：每天 21:45 与 22:15（北京时间）各跑一次，抓不到写 `pending`；同一条工作流顺带抓竞彩赛果
- 上午 11:05 另跑一趟只抓当日与次日赛程，供选场用
- 需要在本仓库 Settings → Secrets 里配 `DATA_REPO_TOKEN`，是一个能写数据仓的 PAT

手动补抓：

```bash
node scripts/fetch-draws.mjs 2026-11-25
node scripts/fetch-matches.mjs 2026-11-26
```

赛程这次抓失败会沿用上一份成功数据（标 `stale`），不会把好数据冲成 `pending`。

## 数据长什么样

一天一个文件：你写的 `tickets/YYYY-MM-DD.json`、抓来的 `draws/YYYY-MM-DD.json`，以及选场参考的 `matches/YYYY-MM-DD.json`。按日期分片是为了两台设备改不同天时不打架；同一天撞车时按 id 合并，删除用 `removed` 墓碑记住，409 会自己重读重试。读取时远端与本地做并集，远端删过的不会被本地复活。

格式由 `core/codec.js` 管，带 `schema` 版本号，有迁移函数。

## 分层

```
core/        纯函数，零 IO 零 DOM（规则、判定、编解码）
adapters/    存储与凭据（GitHub、IndexedDB、内存）
app/         编排：合并、冲突重试、离线队列
ui/          界面，只调 app/
```

`core/` 不认识 GitHub、不认识 IndexedDB，换成别的后端只动 `adapters/`。详见 [ARCHITECTURE.md](ARCHITECTURE.md)。

## 已知限制

- 竞彩只认 90 分钟比分（含补时，不含加时和点球），和官方玩法口径一致
- 浮动奖（双色球一/二等奖、大乐透一/二等奖）只取当期官方公布值
- 大乐透追加只影响浮动奖的 80%，不参与固定奖判级
- 抓取失败需要人工补，没有"重试到成功"的兜底
- 赛程只收"在售"的场次，停售早的场次可能抓不到，可以直接手填场次信息
- 竞彩没有一二等奖级别，看注数；过关方式按官方表校验，超出表的一律拒绝
- debug apk 未签名发布版，装的时候要允许未知来源

## 许可

MIT
