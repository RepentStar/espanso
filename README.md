# Espanso 个人配置

本仓库用 Git 同步 espanso 的触发词和应用配置，目标系统为 Windows，日常配合 Weasel (Rime) 中文输入法使用

## 目录结构

```text
espanso/
├── config/
│   ├── default.yml          # 全局配置：搜索快捷键、启停键、剪贴板保留、正则缓冲
│   └── terminal.yml         # 终端应用专属配置：改用剪贴板粘贴
├── match/
│   ├── base.yml             # 通用触发词：日期时间、UUID、密码、正则井号、分隔线、签名
│   ├── markdown.yml         # 写作与 Markdown：Mermaid、Front Matter、引用块、邮件表单
│   └── personal.yml         # 个人信息（本机私有，已在 .gitignore 中忽略）
├── templates/
│   └── personal.yml         # personal.yml 的模板（放在 match/ 外，避免被 espanso 加载）
├── .gitignore
└── README.md
```

espanso 会扫描 `match/` 目录下的所有 `.yml` 文件。模板统一放在 `templates/` 里，复制进 `match/` 才会生效。修改 YAML 保存后，espanso 默认自动重载（`auto_restart: true`）

## 新机安装与同步

1. 安装 espanso（Windows 10/11）：

   从官网下载安装包：https://espanso.org/

   可选依赖：`:uuid`、`:pw` 和 `:h1` 至 `:h6` 用 Python 内联脚本生成，要求 `python` 在系统 PATH 中

2. 从开始菜单启动一次 Espanso，确认托盘出现图标后，右键托盘图标选择 Exit 退出。首次运行会自动生成默认目录 `%APPDATA%\espanso`

3. 在 PowerShell 里备份默认目录并克隆本仓库：

   ```powershell
   Rename-Item "$env:APPDATA\espanso" "$env:APPDATA\espanso.bak"
   git clone https://github.com/RepentStar/espanso "$env:APPDATA\espanso"
   ```

   想把仓库放在其他目录（例如 `D:\repos\espanso`）也可以，用符号链接挂到默认配置路径即可：

   ```powershell
   # PowerShell 管理员窗口执行
   # New-Item -ItemType SymbolicLink -Path "$env:APPDATA\espanso" -Target "D:\repos\espanso"
   ```

4. 生成本机的个人信息文件并填入真实内容：

   ```powershell
   Copy-Item "$env:APPDATA\espanso\templates\personal.yml" "$env:APPDATA\espanso\match\personal.yml"
   nvim "$env:APPDATA\espanso\match\personal.yml"
   ```

5. 从开始菜单启动 Espanso。打开记事本，切到英文输入状态，输入 `:date` 验证，应展开成 `2026-12-25` 格式的当天日期

## 基本用法

### Weasel 输入法与中英文标点

`:date` 这类触发词都以半角冒号开头。Weasel 在中文标点模式下打出的 `:` 是全角 `：`，espanso 识别的是半角 `:`

日常使用方式：打触发词前按一下 `Shift` 切到英文状态输入。如果你希望中文模式下也能直接输入半角 `:`，可以在 Weasel 对应方案配置的 `punctuator` 里调整冒号的映射

### 搜索栏

按 `ALT+SHIFT+SPACE` 打开搜索栏，输入关键词后回车插入。常用项都配置了 `label` 和中文 `search_terms`，支持直接搜中文，例如"日期"、"邮件"、"签名"、"密码"

### 触发与编辑技巧

- 撤销展开：刚展开完立刻按一次 `Backspace` 可撤回替换，还原为原触发词（`undo_backspace` 默认开启）
- 多项选择：输入 `:sig` 会弹出列表，上下键加回车选择英文或中文签名
- Forms 表单：输入 `:mail` 会弹出填写窗口，在表单里填好主题和正文后点击确认按钮提交
- 光标定位 `$|$`：模板里的 `$|$` 会被替换成光标落点。多行文本的定位通过模拟左方向键完成，在开启自动缩进的编辑器里可能偏移，多字段场景优先用 Forms 表单

### 内置辅助指令

以下指令在任何可输入文本的窗口里直接打即可触发：

| 指令        | 作用                                                                                 |
| ----------- | ------------------------------------------------------------------------------------ |
| `#pdetect#` | 把当前窗口的 `title`、`exec`、`class` 粘贴到输入框，写应用过滤规则前先用它确认真实值 |
| `#acfg#`    | 弹窗显示当前生效的完整配置（包含内置补丁标记）                                       |
| `#pacfg#`   | 把当前生效的配置粘贴到当前输入框                                                     |

### 一次触发的完整链路

```mermaid
flowchart TD
    A["输入触发词，如 :date"] --> B{"半角冒号且输入法处于英文/直出状态?"}
    B -- "否，打出全角字符或被拼音截获" --> C["按 Shift 切英文后重新输入"]
    C --> A
    B -- "是" --> D["espanso 匹配触发词"]
    D --> E{"命中应用专属配置?"}
    E -- "命中，如 terminal.yml" --> F["按配置用 backend: clipboard 粘贴"]
    E -- "未命中" --> G["默认 auto：短文本逐键注入，超 100 字用剪贴板"]
    F --> H["粘贴后恢复原剪贴板内容"]
    G --> I["展开完成，可按 Backspace 撤销"]
    H --> I
```

## 快捷项列表

所有触发词互无前缀包含关系，输入长触发词时不会先被短词截断

### 日期与时间（`match/base.yml`）

| 触发词           | 输出示例           | 说明                                         |
| ---------------- | ------------------ | -------------------------------------------- |
| `:date` / `:day` | `2026-12-25`       | ISO 格式当天日期，`:date` 和 `:day` 互为别名 |
| `:time`          | `14:30`            | 当前时分                                     |
| `:now`           | `2026-12-25 14:30` | 日期加时间，适合日志和笔记时间戳             |
| `:tom`           | 明天的日期         | 偏移量 `+86400` 秒                           |
| `:yest`          | 昨天的日期         | 偏移量 `-86400` 秒                           |

### 工具与文本（`match/base.yml`）

| 触发词         | 输出示例               | 说明                                                       |
| -------------- | ---------------------- | ---------------------------------------------------------- |
| `:uuid`        | `c63824e4-...`         | Python 生成的小写 UUID                                     |
| `:pw`          | 20 位随机字符串        | Python `secrets` 生成的大小写字母加数字密码                |
| `:h1` 至 `:h6` | `#` 至 `######`        | 正则捕获数字 `1~6`，可单独成行再打字，也可做 Markdown 标题 |
| `:hr`          | `--------------------` | 20 字符分隔线                                              |
| `:sig`         | 英文或中文签名         | 同名触发词弹窗二选一                                       |

### 写作与 Markdown（`match/markdown.yml`）

| 触发词   | 输出                  | 说明                                     |
| -------- | --------------------- | ---------------------------------------- |
| `:mmd`   | ` ```mermaid ` 代码块 | 光标落在代码块第一行                     |
| `:front` | YAML Front Matter     | 自动填入当天日期，光标落在末尾正文起始行 |
| `:qclip` | `> 剪贴板内容`        | 读取剪贴板并包成 Markdown 引用块         |
| `:mail`  | 邮件模板              | 弹出表单填写主题和多行正文               |

### 个人信息（`match/personal.yml`，需自行修改）

| 触发词   | 默认占位内容            | 说明           |
| -------- | ----------------------- | -------------- |
| `:email` | `your.name@example.com` | 常用邮箱       |
| `:tel`   | `13800000000`           | 手机号码       |
| `:addr`  | `省市区街道详细地址`    | 收件或联系地址 |

### 自己新增触发词时的约定

- 触发词统一带 `:` 前缀，并检查不与现有触发词互为前缀
- `replace` 以特殊符号（`"`, `'`, `{`, `[`, `#` 等）开头或包含 `: ` 时用双引号包起来；多行文本用 `|` 块标量
- 动态变量类匹配建议补上 `label` 和 `search_terms`，否则搜索栏预览只会显示 `{{变量名}}`
- 动态生成优先用 `type: script` 配 `args: [python, -c, ...]`：参数逐个传递，不经 shell 引号转义，启动也快。用 `type: shell` 时注意 espanso 在 Windows 默认走 PowerShell 执行 `cmd`，不要再往里套一层 `powershell -Command "..."`（外层会把 `$_` 等变量提前展开）；想跑批处理命令就显式加 `shell: cmd`

## 应用专属配置与 Neovim

### 终端配置 `config/terminal.yml`

当前对 `WindowsTerminal.exe`、`wezterm-gui.exe`、`alacritty.exe`、`mintty.exe` 启用了 `backend: clipboard`。终端里逐键模拟输入容易遇到回显延迟或中文输入法拦截，剪贴板粘贴更稳定。匹配依赖进程路径（`filter_exec`），在对应终端里输入 `#pdetect#` 可以看到 espanso 实际检测到的 `exec`

### 应用专属配置的两条规则

- 文件覆盖顺序：espanso 同一时刻只应用一份匹配到的专属配置。多个文件同时命中时，按文件名字母顺序取第一份（不含 `default.yml`）。需要优先级时在文件名前加数字前缀，例如 `00_nvim.yml` 排在 `terminal.yml` 前面
- 内置补丁：espanso 给部分终端预置了补丁（例如修改 `paste_shortcut` 和延迟）。在窗口内输入 `#acfg#`，第一行末尾有 `(PATCHED: ...)` 表示补丁生效中。补丁行为影响展开时，在对应应用配置文件里加 `apply_patch: false` 关闭

## 个人信息与 Git 同步策略

`match/personal.yml` 已写入 `.gitignore`，手机号、邮箱和地址不会进入提交记录

换机克隆后按「新机安装与同步」第 4 步，从 `templates/personal.yml` 复制生成 `match/personal.yml`。以后给个人信息加新字段时，同时改 `templates/personal.yml` 并提交，各台电脑拉取后自行把新字段合并进本地的 `match/personal.yml`

## 日常维护与排障

```powershell
# 查看 espanso 当前加载的所有触发词（用于检查 YAML 是否生效）
espanso match list

# 查看运行日志（排查注入失败、脚本报错）
espanso log

# 未添加 PATH 时使用全路径：
# & "$env:LOCALAPPDATA\Programs\Espanso\espansod.exe" match list
```

| 现象                           | 排查与处理                                                                                                                            |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------- |
| 打了触发词毫无反应             | 看托盘图标是否被禁用（托盘右键 Enable）；确认输入的是半角 `:`；用 `espanso match list` 确认规则已加载                                 |
| 冒号变成 `：`                  | Weasel 中文标点所致，按 `Shift` 切英文模式后再打触发词                                                                                |
| 粘贴出旧剪贴板内容或漏字       | 目标应用响应慢，在该应用的专属配置里加大 `pre_paste_delay: 500`（默认 300ms）                                                         |
| 展开后按 Backspace 没还原      | 检查是否按了多次或间隔太久，展开后紧接着按第一次 Backspace 触发还原                                                                   |
| `:uuid` / `:pw` 展开报错或为空 | 打开终端运行 `python --version` 检查 PATH；也可用 Python 全路径（如 `C:\Program Files\Python314\python.exe`）替换 `args` 的第一个元素 |
| 想快速临时停用全部展开         | 当前 `toggle_key: OFF`，从托盘右键 Disable；也可在 `default.yml` 设 `toggle_key: RIGHT_CTRL` 双击右 Ctrl 切换，避开左侧常用快捷键     |
