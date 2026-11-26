# PTShot

**面向影片发布场景的一站式 Windows 截图与图床上传工具：原尺寸截图 → 超限无损优化 → Pixhost 高清直链 → 一键复制 BBCode。**

PTShot 采用基于 **Material 3 Expressive** 的原生桌面界面（Electron + React），底层由纯 Python 标准库驱动截图、无损压缩与上传流程。默认窗口尺寸为 `1120 × 820`，围绕「截图」「结果」「设置」三个核心页面组织，开箱即用。

- 项目地址：[github.com/jyh9521/PTShot](https://github.com/jyh9521/PTShot)

---

## 核心特性

- **原尺寸高质量截图**：直接调用上游 [Mosaic CLI](https://github.com/mosaicvideo/mosaic) `0.1.10`，默认均匀截取 6 张原尺寸 PNG，也支持生成带时间戳与影片信息的总览拼图。
- **按需无损优化**：仅当图片大小**严格大于 10,000,000 字节**时，在副本上使用 [oxipng](https://github.com/oxipng/oxipng) `10.2.1` 执行无损压缩，绝不改动源影片与原始截图，也不做有损降质或静默缩放。
- **真正的 Pixhost 高清直链**：免 API Key 上传，显式关闭图床有损转码，并从展示页解析并校验真实 PNG 原图直链，一键复制全部直链或 BBCode。
- **独立任务目录与断点续传**：每次运行自动隔离输出，每步原子写入状态文件；支持导入历史 `session.json` 续传未完成图片，避免重复上传。
- **开箱即用 & CLI 双模式**：Windows 打包版内置完整运行环境与全部外部工具，同时保留独立命令行模式便于批量脚本调用。

---

## 快速上手

### 方式一：使用 Windows 打包版（推荐）

下载并解压打包版后，保持整个目录完整，直接双击 **`PTShot-M3E/PTShot.exe`** 运行。打包版已内置 Electron、Python 工作进程及全部 5 项外部引擎，无需额外安装 Python 或 Node.js。

### 基本流程

1. **添加影片**：选择单个影片或整个文件夹，也可直接将影片拖入窗口。
2. **配置参数**：选择输出模式（原图 / 拼图 / 两者），设置截图张数、保存目录与是否自动上传。
3. **执行任务**：点击底部的「开始截图并上传」。
4. **导出链接**：任务完成后，在结果页点击「复制全部 BBCode」或「复制全部直链」。

导出的 BBCode 示例：

```text
[img]https://img3.pixhost.to/images/目录/图片.png[/img]
[img]https://img3.pixhost.to/images/目录/另一张.png[/img]
```

> 复制的内容始终为**高清原图直链**（而非缩略图或展示页链接）。在结果页还可以预览图片、打开本地文件，或载入历史 `session.json` 继续处理未完成的图片。

---

## 画质与上传机制

为了满足对截图画质和文件完整性要求较高的发布场景，PTShot 遵循以下处理规则：

- **无损优化触发条件**：仅当单张 PNG 体积 `> 10,000,000` 字节时触发 `oxipng`，等于阈值时直接跳过优化。
- **安全优化参数**：在独立副本上运行 `oxipng -o 4 --strip safe --timeout 120`，不启用 `--alpha` 或 `--scale16`，源影片与 `originals/` 中的原图保持只读不动。
- **超限兜底策略**：若无损优化后文件仍超出图床限制，程序会保留文件、将其标记为超限并继续处理其余图片，不会静默缩小分辨率或转换为有损格式。
- **原图上传与直链校验**：调用 Pixhost 时固定传参 `optimize_for_web=0` 以避免图床转为有损 WebP 或缩放；随后解析 API 返回的展示页并校验返回资源的 PNG 类型与原始尺寸，确保拿到真实原图地址。
- **拼图宽度说明**：拼图总宽度由 Mosaic 按列数与间距进行网格取整，实际宽度可能比设定值小几像素（例如目标 `1280px`、2 列、`10px` 间距时实测输出为 `1278px`）。
- **隐私与分级**：Pixhost 无需 API Key，可在设置页选择普通内容或成人内容分类；程序仅上传生成的截图，不会上传源影片。

---

## 输出目录与断点续传

每次任务都会创建一个独立目录，同名影片按来源分别存放，互不覆盖：

```text
PTShot-<任务标识>/
├── originals/       # 原始截图
├── optimized/       # 仅超 10 MB 时生成的无损优化副本
├── session.json     # 每张图片的状态、尺寸、展示页与高清直链
├── urls.txt         # 本次成功上传的全部高清直链
├── bbcode.txt       # 本次成功上传的全部 BBCode
└── run.log          # 运行日志
```

### 续传与取消行为

- **原子保存**：任务状态与导出文件在每一步均以原子方式落盘，中断后不会损坏已有记录。
- **智能续传**：载入历史 `session.json` 时会自动跳过已上传成功的图片；若已有展示页回执但原图直链解析失败，仅重试解析步骤，不重复上传。
- **防重复策略**：上传请求（POST）默认不自动重试，以避免响应丢失导致重复上传；但若在服务端已接收文件、客户端尚未收到回执时断网，手动重试仍可能产生重复上传。
- **安全取消**：取消任务会立即终止正在运行的截图或优化子进程并保留已完成结果；网络请求超时为 90 秒，若在取消前已收到回执，会先保存结果再结束任务。
- **适用范围**：历史续传针对已登记在 `session.json` 中的图片；如果某部影片在截图阶段就失败或被取消，重新添加该影片即可。

---

## 外部依赖

设置页支持对各项依赖进行路径指定、重新检测以及一键安装缺失组件：

| 组件 | 版本与用途 |
| --- | --- |
| **Mosaic CLI** | `0.1.10`，负责影片截图与总览拼图生成 |
| **oxipng** | `10.2.1`，负责超限 PNG 的无损体积优化 |
| **FFmpeg / ffprobe** | 自动下载锁定为 `9.0.2 essentials`，也可复用本机已有安装 |
| **MediaInfo CLI** | `26.10`，负责读取影片元数据 |

- 所有自动下载的来源地址与 SHA-256 校验值均锁定在 [`dependencies.lock.json`](dependencies.lock.json)。
- 工具仅安装到应用自有的工具目录，不修改系统 `PATH`。
- 查找优先级：`手动指定路径` → `应用工具目录` → `系统 PATH`。Mosaic 运行时使用独立 TOML 配置。

---

## 命令行模式（CLI）

除了图形界面，也可以直接在终端调用批处理命令：

```powershell
# 检查依赖与运行环境
python -m ptshot doctor

# 截取 6 张原图并上传
python -m ptshot run "D:\影片\movie.mkv" --count 6 --output "D:\截图"

# 同时生成原图与 4x4 拼图（不上传）
python -m ptshot run "D:\影片\movie.mkv" --mode both --cols 4 --rows 4 --width 3840 --no-upload

# 从历史会话继续上传未完成图片
python -m ptshot resume "D:\截图\PTShot-...\session.json"
```

---

## 开发、测试与打包

### 环境要求

- **Node.js 24**
- **Python 3.11+**（工作进程仅依赖 Python 标准库，无需额外第三方 Python 运行时包）

### 本地开发启动

```powershell
npm ci
python scripts/prepare_electron.py
python -m ptshot install-tools
npm start
```

已有构建产物时，也可直接双击 `启动工具.cmd` 或运行 `python -m ptshot` 启动新版桌面界面。

### 运行测试

```powershell
$env:PYTHONUTF8 = '1'
python -m unittest discover -v
npm run build
npx playwright install chromium
npm test

# 集成烟测（需要外部工具；--live 会上传合成测试图并校验下载字节）
python scripts/integration_smoke.py
python scripts/integration_smoke.py --live

# 桌面端真实流程测试（需本地集成测试样例）
npm run test:desktop
```

### 构建 Windows 打包版

```powershell
python -m pip install -r requirements-build.txt
npm run package:win
node scripts/desktop_smoke.mjs --packaged --live
python scripts/archive_windows.py
```

构建完成后，自包含目录位于 `dist/PTShot-M3E/`，归档压缩包输出为 `dist/PTShot-0.2.0-Windows-x64.zip`。归档脚本会在打包前检查磁盘空间，并对生成的 ZIP 重新打开校验无误后再替换旧包；增量打包仅更新程序文件，不会删除用户输出目录。

---

## 项目结构与相关文档

- `frontend/`：React + M3 Expressive Web `1.8.0` 前端，所有字体与图标均本地打包。
- `desktop/`：Electron `45.2.3` 桌面壳，提供隔离的本地渲染环境与最小化 IPC 接口，不开启本地 HTTP 服务。
- `ptshot/bridge.py`：基于 JSON-lines stdio 的工作进程通信桥，负责推送任务进度与取消事件。
- `ptshot/core.py` / `pipeline.py` / `network.py` / `tools.py`：核心数据模型、任务编排、Pixhost 交互与依赖管理。

相关文档与上游链接：

- [Material 3 Expressive 设计与实现说明](docs/MATERIAL_3_EXPRESSIVE.md)（注：M3 Expressive Web 为独立开源实现，非 Google 官方产品）
- [第三方组件与许可证说明](THIRD_PARTY.md)（打包版内同样附带完整许可证文件）
- 上游项目：[Mosaic](https://github.com/mosaicvideo/mosaic) · [Mosaic CLI 文档](https://mosaicvideo.github.io/cli.html) · [oxipng](https://github.com/oxipng/oxipng) · [Pixhost API](https://pixhost.to/api/index.html)
