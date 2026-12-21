# TripMate｜AI 智能旅行规划助手

输入目的地、天数、人数和人均预算，生成每日行程。想换景点或放慢节奏，可以在页面底部继续和 AI 商量。

以下步骤适用于 Windows PowerShell。**基础功能只需要 Python、项目依赖、DeepSeek 和千问的密钥。已有对应环境变量就不用创建 `.env`。只有美团查询需要 Node.js。**

## 已配置过？直接启动

在包含 `app.py` 的文件夹空白处右键，选择“在终端中打开”，运行下面的命令。

```powershell
python -m streamlit run app.py
```

浏览器没有自动打开时，点击终端显示的 Local URL，通常是 <http://localhost:8501>。使用期间保持终端开启。**停止时回到终端按 Ctrl+C**。只关闭网页不会停止服务。

## 第一次使用 · 必做

### 1. 检查 Python 并安装依赖

解压项目，打开能看到 `app.py` 和 `requirements.txt` 的文件夹，在这里打开 PowerShell。以下命令都在这个窗口运行。

```powershell
python --version
```

显示 Python 3.10 或更高版本就可以继续。如果找不到命令，前往 [Python 下载页](https://www.python.org/downloads/windows/) 安装 Python 3.12，安装时勾选 Add Python to PATH，再重新打开终端。

首次使用或更新依赖后运行一次，平时启动可跳过。

```powershell
python -m pip install -r requirements.txt
```

### 2. 检查已有密钥，只申请缺少的那一个

下面的命令只显示是否读取成功，不会打印密钥。

```powershell
python -c "from dotenv import load_dotenv; import os; load_dotenv('.env'); has=lambda k: bool(os.getenv(k,'').strip()); print('DeepSeek',has('DEEPSEEK_API_KEY')); print('Qwen',has('Qianwen_API_KEY') or has('DASHSCOPE_API_KEY')); print('AMap',has('AMAP_KEY')); print('Meituan',has('MEITUAN_TRAVEL_TOKEN'))"
```

**DeepSeek 和 Qwen 都显示 True 就跳到第 4 步。** AMap 和 Meituan 显示 False 不影响基础规划。True 只说明读到了值，实际权限和额度要在生成时确认。

| 服务 | 获取方式 | 变量名 |
| --- | --- | --- |
| DeepSeek（必需） | 登录 [DeepSeek 开放平台](https://platform.deepseek.com/api_keys)，创建并复制 API Key | `DEEPSEEK_API_KEY` |
| 千问（必需） | 登录 [阿里云百炼](https://bailian.console.aliyun.com/)，选择北京地域，开通模型服务，在 API Key 管理中创建密钥 | `DASHSCOPE_API_KEY` 或 `Qianwen_API_KEY`，二选一 |
| 高德（可选） | [高德控制台](https://console.amap.com/dev/key/app) → 应用管理 → 创建应用 → 添加 Key → 选择“Web 服务” | `AMAP_KEY` |
| 美团（可选） | 打开[美团旅行助手](https://developer.meituan.com/ai-hub/skill-list/detail/12)，在“Token 管理流程”中进入创建链接，按提示入驻个人开发者并创建 Token | `MEITUAN_TRAVEL_TOKEN` |

千问优先读取非空的 `Qianwen_API_KEY`，其次读取 `DASHSCOPE_API_KEY`。默认模型为 `qwen-plus`，通常无需配置 `QWEN_MODEL`。

### 3. 保存缺少的密钥 · 两种方法选一种

**方法 A · Windows 用户环境变量**

1. 按 Win + R，输入 `sysdm.cpl` 并回车。
2. 打开“高级” → “环境变量”，在上方“用户变量”中点击“新建”。已存在的变量请选中后点“编辑”。
3. 变量名填上表中的名称，变量值只粘贴对应密钥，不加引号。每个服务单独保存，逐层点击“确定”。
4. 完全退出并重新打开终端。如果用编辑器内置终端，重新打开编辑器。回到项目文件夹，重复第 2 步检查。

**方法 B · 只给本项目使用的本地文件**

在项目终端运行以下命令。已有 `.env` 时会保留原文件。

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
notepad .env
```

在对应等号后粘贴密钥，保存文件。示例如下，替换中文占位内容，没用到的可选项留空。

```dotenv
DEEPSEEK_API_KEY=你的DeepSeek密钥
Qianwen_API_KEY=你的百炼北京地域密钥
AMAP_KEY=
MEITUAN_TRAVEL_TOKEN=
```

已有同名环境变量时，程序优先读取环境变量。不要把密钥写进 `.env.example`、源码、聊天消息或演示截图。分享项目压缩包前移除 `.env`，Git 忽略规则不会替你过滤压缩包。

### 4. 启动并试跑一次

```powershell
python -m streamlit run app.py
```

先不勾选可选功能。目的地填“杭州”，3 天、2 人、人均 5000 元，特殊要求填“希望去西湖和灵隐寺，上午九点后出发”。确认全团预算为 10000 元，点击“生成我的旅行计划”。看到逐日行程和审查记录就完成了首次配置。

## 如何继续修改行程

在页面底部输入要求，按回车发送。例如先说“第二天改成室内活动”，再说“保留刚才的调整，把第三天的购物换成博物馆”。

- 每轮结合上一版和历次反馈，重新生成并审核完整行程。展开“查看历次行程和修改要求”可以对照旧版。
- 对话沿用首次提交的表单。要改目的地、人数、预算、日期或服务选项，请在上方修改后重新生成。成功后会开启新对话。
- 修改失败会保留上一版。对话仅保存在当前网页会话，刷新网页、关停程序或开启新对话前，请复制需要保留的行程。
- 表单、反馈和行程会按处理需要发送给千问和 DeepSeek。每次生成或修改通常调用千问两次、DeepSeek 一次，最多再自动修订两轮，每轮各加一次。按服务商规则计费，请勿填写身份证号等敏感信息。

## 按需开启 · 全部可跳过

### 天气预报 · 无需密钥

填写出发日期并勾选天气选项，核对城市，重名时可输入英文名。返程日期可留空，填写后首尾两天都计入天数。[Open-Meteo](https://open-meteo.com/) 和 GeoNames 提供地点及天气数据，每次查询一个城市，最多覆盖当地今天起 16 天。查询失败仍可生成行程。预报不会在后台更新。

### 高德路线 · 只需 Web 服务 Key

按第 2、3 步配置 `AMAP_KEY` 后重启程序。勾选“使用高德规划每日市内路线”，选择驾车、公共交通（含地铁）或步行。每版行程会额外调用千问提取站点，并向高德查询地点和相邻路段。只统计成功路段，不含游览时间。请核对同名地点和实际交通状况。

### 美团往返票和酒店 · 需要 Token 和命令行工具

“偏好往返方式”独立于高德市内交通。勾选美团后，机票（默认）查询往返航班，高铁/火车查询往返列车并优先高铁动车，自驾只查酒店并优先考虑停车。查询往返票需要出发城市和出发日期，返程日期可按天数推算。预算勾选框决定是否计入往返交通费用，不影响票务查询。美团报价在行程生成后返回，不会自动替换预算估算。

先按第 2、3 步配置 `MEITUAN_TRAVEL_TOKEN`。项目会为查询临时生成美团工具所需的配置文件，无需手工创建。

1. 运行 `where.exe mttravel`。如果显示安装路径，直接跳到第 4 项。
2. 运行 `node -v` 和 `npm.cmd -v`。都有版本号就跳到下一项。否则从 [Node.js 官网](https://nodejs.org/) 下载 LTS 版，按默认选项安装，重新打开终端。
3. 执行以下命令安装并检查[美团旅行工具](https://www.npmjs.com/package/@meituan-travel/travel-cli)。

```powershell
npm.cmd install --global @meituan-travel/travel-cli
where.exe mttravel
```

4. 重启项目，填好出发城市、目的地、出发和返程日期，勾选美团查询再生成。查询可能需要 1–2 分钟。勾选后每次生成或修改会将本版行程发送给美团，按住宿夜查询商圈和酒店，请勿填写隐私信息。价格和可订情况以实际平台为准。

## 常见问题

| 现象 | 处理办法 |
| --- | --- |
| 找不到 app.py | 在终端执行 `Get-Location`，确认当前目录包含 app.py |
| 提示缺少模块或找不到 fragment | 重做第 1 步安装依赖，确保 Streamlit 至少为 1.37 |
| 已保存密钥仍显示 False | 检查变量名、空格和文件名是否误为 .env.txt，重开终端和编辑器 |
| 读取成功但接口报错 | 检查账号额度、模型权限、密钥有效性和百炼地域。更换密钥后停止并重新启动 |
| 想关停或重启 | 在启动程序的终端按 Ctrl+C，等命令提示符出现。重启时再次运行启动命令 |

## 团队开发与测试 · 可选

`app.py` 管理表单和会话，`workflow.py` 串联各阶段。千问通过 `review_agent.py` 提取需求和复核，`budget_agent.py` 本地计算预算，DeepSeek 通过 `planner_agent.py` 规划和修订。天气、路线、机酒分别由 `weather_agent.py`、`amap_agent.py`、`meituan_agent.py` 处理。

运行自动化测试可检查预算、协作、表单和对话等逻辑。模拟接口测试无法证明真实密钥可用，页面完整性分数也不能验证开放时间、票价或预约情况。

```powershell
python -m unittest discover -v
```

## 保存行程、切换版本与查看地图

- 在旅行偏好框填写偏好。生成时可展开状态栏查看实际执行阶段。
- 点击“导出本版旅行计划”保存离线 HTML，浏览器打开后按 Ctrl+P，选择“另存为 PDF”。导出包含本版行程、预算和已查询的路线表等，不含交互地图和历史对话。关闭或刷新前请先导出，浏览器可能不弹出确认框。
- “上一版”和“下一版”可免调用模型切换版本。从旧版发起修改并成功后，后续版本会被替换。
- 高德默认选择首个有效地点，各段可单独修改交通方式。按需勾选“显示每日景点连线地图”，地图按编号展示已匹配站点，直线仅表示游览顺序。底图需联网，坐标可能有偏移。
- Windows 美团工具会检查 PATH、常用安装目录和 npm 全局目录。若使用自定义路径，可在用户环境变量或项目 .env 中设置 `NODE_EXE=D:\软件\nodejs\node.exe`（换成实际完整路径）。若 npm 全局目录也自定义，设置 `NPM_CONFIG_PREFIX` 为 `npm.cmd prefix -g` 返回的目录。更改后重启程序。
