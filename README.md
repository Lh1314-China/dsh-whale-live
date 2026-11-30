# 鲸鱼直播台 · dsh-whale-live

版本 0.3.4 · MIT · [仓库](https://github.com/Lh1314-China/dsh-whale-live)

把 B 站直播的场次、弹幕、语音和皮套收进一个 DSH 插件：左侧栏一个面板，模型用两个工具开播、听弹幕、说话、记事、下播，并把值得留下的片段排成入忆候选。

## 它能做什么

- 左侧栏面板：本场状态、开播/下播、闭嘴、皮套、刷新；「准备」页可以架设备、跑自检、开关蹲点；「入忆候选」页可以查看、销账、退回。
- 场次记录：每场在数据目录下生成 `场次/<id>/`，含 `meta.json`、`直播.jsonl`、`会话.md`；面板每 6 秒刷新一次说话、弹幕、记事的条数。
- 弹幕监听：轮询 B 站直播间接口，`listen` 等一段时间收新弹幕；`watch` 每 2 秒轮询一次，有新弹幕就叫醒模型。
- 语音：`whale_say` 调 `runtime/say.py`，用 edge-tts 合成 mp3，再用 Windows MCI 播放；可随时掐断。
- 皮套：检测 VTube Studio 的 8001 插件 API，能通过 Steam 拉起；配置 `vtubeDir` 后，说话时按音量包络推 `MouthOpen`，还能触发 VTS 热键和表情。
- 架设备：按配置拉起 VTube Studio、OBS、直播间页面；只准备，不开始推流。
- 自检：逐项报告数据目录、Python/edge-tts、B 站凭据、直播间、VTS、嘴型驱动、OBS、直播姬。
- 入忆候选：`propose` 只是排队；真正写进 cortex 要模型自己调 `cortex_write`，再用 `commit` 销账。

### 工具

| 工具 | 做什么 |
| --- | --- |
| `whale_live` | 直播台主工具：`open` / `listen` / `note` / `close` / `propose` / `memory_list` / `commit` / `reject` / `avatar` / `vts` / `stage` / `diagnose` / `read` / `status` / `watch`。 |
| `whale_say` | 用 edge-tts 念一句话；`action=say` / `stop` / `status`，默认打断上一句。 |

`whale_live` 的关键动作：

- `open`：开一场（或接上当前场），返回角色卡、最近观察笔记、上一场尾部；弹幕源跳过开播前的旧消息。
- `listen`：等 `waitSec` 秒收新弹幕，自动记进本场；没有新话就返回空。
- `note`：`target=session` 记本场；`target=diary` 按观众记进观察笔记；`target=consciousness` 按 `section` 记进角色卡。
- `close`：下播并返回本场摘要，提示模型自己挑 1-3 件留下。
- `avatar` / `vts`：皮套状态、拉起、等 8001；热键、表情、嘴型。
- `stage` / `diagnose`：架设备 / 自检。

## 装之前要知道

- 只支持 Windows：依赖 `cmd.exe`、`tasklist` 和 Windows MCI 播放。
- 说话依赖本机 Python 和 `edge-tts`；edge-tts 会联网到微软语音服务，离线时 `whale_say` 会失败并返回错误。
- 皮套要 VTube Studio（Steam App `1325860`），并在 VTS 里开启插件 API（默认端口 8001）。只开 VTS 不会自动动嘴：嘴型、热键、表情还需要把 `vtubeDir` 指向包含 `vts_client.py`、`vts_speak.py` 的驱动目录；本包不自带这两个脚本。
- OBS 和直播姬是可选的：插件只按 `obsPath` 拉起 OBS，不会点「开始推流」；直播姬需要管理员权限，插件只检测、不自动拉起。
- 没开播时 `listen` 收不到弹幕：会等满 `waitSec` 后返回空，接口报错时会在结果里说明；`open` 只建本地场次，不会替你开播。B 站接口偶发失败，`listen` 会把错误带回，不会假装有人说话。
- 弹幕走 B 站公开接口，可不填 `credentialFile`；填了 cookie JSON（`sessdata` / `bili_jct` / `buvid3` / `dedeuserid`）后，自己发的弹幕才能被标成 `self`。
- 插件本身不读摄像头、麦克风；OBS 或直播姬采集画面和声音时，由它们自己向系统申请权限。
- 安装或升级后要重启 DSH：工具和 HTTP 是 Host 侧，热更新不会换模块。
- 直播内容只写 `dataDir`；cortex 不会自动收到任何直播内容，只有模型亲手写的才会进记忆。
- 面板 API 只接受本机回环的同源请求，并要求自定义请求头。

## 和谁一起用

| 插件 | 为什么 |
| --- | --- |
| `dsh-cortex-memory` | 下播后先 `propose` 排队，模型再用 `cortex_write` 写进长期记忆，最后 `commit` 销账；直播内容不会自己进 cortex。 |
| `dsh-shiori-shore` | 用 `shore_live_room` 确认直播间是否在播、标题和人气，再决定 `open` / `listen`；开播前也可以用 `shore_login` 检查 B 站登录。 |
| `dsh-whale-sight` | OBS 录播文件可以用 `watch_video` 抽帧回看，核对哪一段值得写进本场记录或入忆候选。 |

## 需要额外装的软件

推荐顺序：Python + edge-tts → VTube Studio → OBS Studio → 直播姬（可选）→ B 站直播账号/开播权限 → 安装本插件 → 改配置 → 重启 DSH。

### Python 3.9+ 与 edge-tts

- 用途：`whale_say` 调 `runtime/say.py` 合成语音；edge-tts 需要联网到微软语音服务。
- 下载：<https://www.python.org/downloads/>；edge-tts 在 <https://pypi.org/project/edge-tts/>。
- 安装：

```powershell
winget install Python.Python.3.12
python -m pip install edge-tts
```

- 装完把 `pythonPath` 指向这个 `python.exe`，例如 `C:\Users\<你>\AppData\Local\Programs\Python\Python312\python.exe`。

### VTube Studio

- 用途：皮套与嘴型；插件通过 8001 端口调用 VTS 的插件 API。
- 下载：Steam 商店页 <https://store.steampowered.com/app/1325860/VTube_Studio/>。
- 安装：在 Steam 里安装并启动，进入 VTS 设置开启「插件 API」（端口 8001）。
- 嘴型、热键、表情还需要 `vtubeDir` 指向包含 `vts_client.py`、`vts_speak.py` 的驱动目录。

### OBS Studio

- 用途：推流和录制；插件只负责拉起，不开始推流。
- 下载：<https://obsproject.com/download>。
- 安装：`winget install OBSProject.OBSStudio`，或从上面的官方页下载；把 `obsPath` 指向 `obs64.exe`。

### 哔哩哔哩直播姬（可选）

- 用途：如果你用直播姬推流；它需要管理员权限，插件只检测进程，不自动拉起。
- 下载：<https://link.bilibili.com/p/eden/download>（或从直播主页右上角「我要开播」进入）。
- 安装后把 `livehimePath` 指向 `livehime.exe`。

### B 站直播账号（前置条件）

- 用途：弹幕和房间信息来自 B 站直播；开播本身要在 B 站完成，实名与直播权限由 B 站判定。
- 地址：<https://live.bilibili.com/>。
- 可选：把已登录浏览器的 `sessdata`、`bili_jct`、`buvid3`、`dedeuserid` 导出成一个 JSON，填到 `credentialFile`。

## 安装

### 一键包（Windows）

1. 解压压缩包到任意目录；
2. 双击 `install.cmd`；
3. 想先看计划，在 PowerShell 里跑 `.\install.ps1 -DryRun`（不会改任何东西）。

装完重启 DSH。

### npm

```powershell
dsh plugin --profile desktop add dsh-whale-live@0.3.4
```

### 配置

装完编辑插件目录里的 `cordis.patch.yml`，在 `whale-live` 的 `config` 下至少填：

| 键 | 说明 |
| --- | --- |
| `roomId` | B 站直播间房号；`0` 表示不连房间 |
| `pythonPath` | 装了 edge-tts 的 `python.exe` |
| `credentialFile` | 可选，B 站 cookie JSON |
| `vtubeDir` | 可选，VTS 驱动目录（含 `vts_client.py` / `vts_speak.py`） |
| `obsPath` / `livehimePath` / `vtsPath` | 可选，外部程序路径 |
| `dataDir` | 数据目录；留空落到 `~/.dsh/whale-live` |
| `voice` / `rate` / `pitch` | edge-tts 音色与语速、音高 |

## 卸载

```powershell
dsh plugin --profile desktop remove dsh-whale-live
```

## 许可

MIT © 2026 Lh1314-China
