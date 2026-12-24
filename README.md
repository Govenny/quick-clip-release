# Quick-Clip

轻量级 Windows 桌面快捷文本与密码输入工具。按下全局快捷键唤起，选择条目后自动切回上一活动窗口并填入光标位置，不常驻任务栏。

[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4?style=flat-square)](https://github.com/Govenny/quick-clip)
[![Go](https://img.shields.io/badge/Go-1.24-00ADD8?style=flat-square)](https://go.dev/)
[![Wails](https://img.shields.io/badge/Wails-v2-DF0000?style=flat-square)](https://wails.io/)


## 功能特性

- **全局唤起与自动填入**：原生 Win32 `RegisterHotKey`（带 `MOD_NOREPEAT`）注册全局热键，用完自动隐藏并切回原焦点窗口粘贴，通过隐形 Owner 窗口避免任务栏闪现。
- **场景感知常用槽位**：根据当前活动窗口（进程名及浏览器页面标题）自动推荐 3 个高频条目，也支持右键手动固定到指定槽位并绑定独立快捷键。
- **长按蓄力直输**：短按走剪贴板粘贴；静止长按条目、槽位或搜索结果触发蓄力动效，松手通过 `SendInput(KEYEVENTF_UNICODE)` 直接键入，不写入剪贴板，适用于禁用粘贴的密码框或远程桌面。
- **动态模板变量**：支持在文本中嵌入 `{{date}}`、`{{clipboard}}`、`{{uuid_short}}`、`{{rand:8}}` 以及执行前弹窗填参的 `{{input:参数名|默认值}}`。
- **Auto-Type 多步自动填表**：支持 `{{tab}}`、`{{enter}}`、`{{clear}}`、`{{delay:ms}}` 等按键动作，可与动态模板变量混用，执行过程中按 `Esc` 或目标窗口失焦会立即中止。
- **多级树状管理与搜索**：支持文件夹嵌套、拖拽排序、实时过滤检索，以及 JSON 明文导入导出。
- **多套外观主题**：内置 `默认浅霜`、`暗夜磨砂`、`暖调素纸`、`极简玻璃`、`富士相纸` 5 套主题，支持 5 档字号联动窗口尺寸和透明度调节。
- **低开销运行**：内置单实例锁（重复启动自动唤醒已有窗口），窗口空闲隐藏后自动回收 Go 堆并切换 WebView2 至 `MemoryUsageTargetLevel = Low` 模式；默认禁用 WebView2 GPU 进程以降低常驻内存。

## 交互与快捷键

| 操作 | 行为 |
| --- | --- |
| `Alt + Space`（默认） | 呼出或隐藏主窗口（可在设置中修改） |
| 单击条目 / 槽位 / 搜索结果 | `Auto Paste` 模式下自动粘贴；`Not Paste` 模式下仅复制 |
| 长按条目 / 槽位 / 搜索结果 | 蓄力完成后松手，直接以键盘事件键入（不经过剪贴板） |
| 搜索框按 `Enter` | 触发第一条匹配结果；搜索为空且仅有一个有效槽位时直接触发该槽位 |
| `Alt + 1` / `Alt + 2` / `Alt + 3` | 触发对应的 3 个常用槽位（可在设置中修改） |
| 右键条目 → 固定至常用槽位 | 将条目固定到槽位 1 / 2 / 3 |
| 托盘图标左键 / 双击 | 显示主窗口 |
| 托盘图标右键 | 打开菜单（显示主界面 / 设置 / 导出 / 导入 / 退出） |
| 新建或编辑弹窗 → `快捷 ?` | 打开应用内 `{{}}` 完整语法文档（支持点击示例直接插入） |

## 模板变量与 Auto-Type 语法

语法统一使用双花括号 `{{...}}`，大小写不敏感。单花括号内容（如 JSON `{"id": 1}`、Shell 命令）及未在白名单内的 `{{...}}` 会原样保留，不会误触发。

### 动态模板变量

| 语法 | 说明 |
| --- | --- |
| `{{date}}` | 当前日期，默认 `YYYY-MM-DD` |
| `{{date:YYYY/MM/DD}}` | 自定义日期格式（支持 `YYYY YY MM DD HH mm ss` 或 Go 时间布局） |
| `{{time}}` / `{{datetime}}` | 当前时间 / 日期时间（默认 `HH:mm:ss` / `YYYY-MM-DD HH:mm:ss`） |
| `{{timestamp}}` / `{{timestamp_ms}}` | Unix 秒级 / 毫秒级时间戳 |
| `{{clipboard}}` | 执行时读取当前系统剪贴板文本（单次渲染内缓存复用） |
| `{{uuid}}` / `{{uuid_short}}` | UUID v4 / 32 位无横杠随机 ID |
| `{{rand:8}}` / `{{rand_num:6}}` | 指定长度随机字母数字串（1–128）/ 纯数字串（1–64） |
| `{{input:参数名}}` | 执行前弹窗手动填写，同名参数自动去重 |
| `{{input:环境\|prod}}` | 带默认值的弹窗输入项 |

### Auto-Type 自动填表

包含以下指令的条目会在列表中显示 `填表` 标识。`Auto Paste` 模式下点击即按步骤直输（不经过剪贴板），`Not Paste` 模式下仅复制原文。

| 语法 | 说明 |
| --- | --- |
| `{{tab}}` / `{{tab:2}}` | 按 Tab 键，按键类指令均支持 `:次数`（1–20） |
| `{{enter}}` / `{{return}}` | 按回车键 |
| `{{clear}}` | 清空当前输入框（`Ctrl+A` → `Backspace`） |
| `{{delay:300}}` | 延时等待指定毫秒（默认 `200`，范围 `10–10000`） |
| `{{esc}}` / `{{space}}` | 按 Esc / 空格键 |
| `{{backspace}}` / `{{delete}}` | 按退格 / 删除键（简写 `{{bs}}` / `{{del}}`） |
| `{{up}}` / `{{down}}` / `{{left}}` / `{{right}}` | 方向键 |

### 示例

```text
# 账号密码登录
admin{{tab}}MyP@ssw0rd!{{enter}}

# 清空默认内容并延时提交
{{clear}}admin{{tab}}{{clear}}MyP@ssw0rd!{{delay:200}}{{enter}}

# 动态 SQL（先复制订单号，再触发）
SELECT * FROM {{input:表名|orders}} WHERE id='{{clipboard}}' AND dt='{{date}}';

# 弹窗填参后自动顺序填表
{{input:账号|admin}}{{tab}}{{input:密码}}{{delay:200}}{{enter}}
```

## 下载与版本说明

软件启动后默认隐藏在系统托盘。

- **Windows 11 版（默认构建）**：启用 Mica 背景材质与透明 WebView。
- **Windows 10 版（`-tags win10` 构建）**：关闭 Win11 专有 Mica 材质冲突，使用实体底色并支持透明度调节。Windows 10 精简版或 LTSC 如未预装运行环境，需自行安装 [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)。

两个版本共享完全相同的业务代码、前端界面、原生热键引擎与激活/失焦逻辑，仅窗口背景合成配置通过 Go build tag 区分打包。

## 从源码构建

### 环境依赖

- Go 1.24+
- Node.js 16+ 与 npm
- Wails CLI v2（`go install github.com/wailsapp/wails/v2/cmd/wails@latest`）

### 常用命令

```powershell
# 开发模式
wails dev

# 构建 Windows 11 默认版
wails build

# 构建 Windows 10 专版
wails build -tags win10 -o quick-clip-win10.exe

# 运行后端单元测试
go test ./internal/...
go test -tags win10 ./internal/...
```

## 数据存储与隐私

所有数据均保存在本地，无任何网络请求或遥测上传：

```text
%AppData%\quick-clip\
├── data\
│   ├── resource.json      # AES-256 加密存储的条目数据（含自动备份恢复）
│   └── usage_stats.json   # 场景使用频次与固定槽位配置
├── config\
│   └── config.json        # 快捷键、主题、字号、透明度与窗口尺寸
└── cache\                 # WebView2 用户数据缓存
```

安全说明：当前版本采用本地固定密钥进行 AES-256 加密以防止数据文件明文暴露，适用于日常快捷文本与测试/工作账号管理；如涉及高敏感凭据，建议配合 `{{input:密码}}` 弹窗动态输入或使用专业密码库。

## 技术栈

- [Go](https://go.dev/) 1.24
- [Wails](https://wails.io/) v2
- [Svelte](https://svelte.dev/) 3 + Vite 3
- Win32 API（`RegisterHotKey` / `SendInput` / `GetClipboardData`）与 WebView2 `ICoreWebView2_19`
