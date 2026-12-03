# Grok Imagine Downloader

[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-3978a8?style=flat)](pyproject.toml) ![macOS | Windows](https://img.shields.io/badge/Platform-macOS%20%7C%20Windows-30363d?style=flat) [![离线检查](https://img.shields.io/github/actions/workflow/status/syy674998887/grok-imagine-downloader/tests.yml?branch=main&label=Tests&style=flat)](https://github.com/syy674998887/grok-imagine-downloader/actions/workflows/tests.yml) [![MIT 许可证](https://img.shields.io/github/license/syy674998887/grok-imagine-downloader?label=License&color=2e8555&style=flat)](LICENSE)

[English](README.md) | 简体中文

轻量命令行工具，将 Grok Imagine 媒体下载到本地，并将可获取的提示词和生成参数写入 `metadata.json`。面向 macOS 和 Windows，使用 Python 标准库和系统中的 `curl`，无需第三方 Python 依赖。

这是使用 Grok 网页接口的非官方工具。接口可返回的资源、数据格式和认证要求可能变化。

## 功能

- 分页读取 Imagine 资源清单，下载生成的视频、图片及上传的参考素材。
- 并发下载、失败重试（包括被限流的资源清单页），并在接口提供大小时校验文件字节数。
- 跳过本地大小符合预期的文件，中断后可重新运行补齐。
- 生成 UTF-8 编码的 `metadata.json`，为有效的本地文件保留已保存的生成参数。
- 缺少生成参数时，默认从来源对话补查提示词和生成设置。

## 范围

下载范围是 `/rest/assets` 接口在 `workspaceKind=WORKSPACE_KIND_IMAGINE_ALL` 条件下为当前账号返回的资源。工具持续翻页，跳过标记为已删除的记录，下载清单中的生成媒体和上传的参考素材。

- 这份资源清单不等同于精确导出 Saved 或 Liked 帖子，不保证包含所有历史资源、变体、HD 版本或视频延长链中的每一步。工具无法重新获取已删除或未被接口列出的资源。
- 对话补查仅适用于已完整下载且带有来源对话 ID 和回复 ID 的生成文件。能否查到提示词取决于 Grok 在对话中保存了哪些数据。
- 项目专注于本地下载和元数据，不提供图库界面、生成媒体、修改或删除云端内容、自动浏览器登录功能。

## 运行要求

- [uv](https://docs.astral.sh/uv/) **或** Python 3.8+。
- `PATH` 中可用的 `curl`。
- 已登录的 Grok 账号，以及 Netscape 格式的导出 cookie 文件。

使用 uv 时，`.python-version` 指定 Python 3.13。项目没有第三方 Python 依赖。

## 准备工作

1. 在已登录的浏览器中打开 <https://grok.com/imagine/saved>。
2. 使用你信任的 cookie 导出工具，以 Netscape 格式导出 `grok.com` 的 cookie。
3. 将文件保存为 `main.py` 同目录下的 `grok.com_cookies.txt`，或通过 `--cookies` 指定其他路径。

cookie 文件包含登录凭据。请妥善保管，不再需要时删除导出的副本。

脚本会尝试根据 macOS 或 Windows 上的 Chrome 版本构造 User-Agent，并在启动时打印。如果检测失败、使用其他浏览器，或认证失败，请用 `--ua` 传入导出 cookie 的浏览器的完整 User-Agent。可在该浏览器的开发者控制台运行 `navigator.userAgent` 获取。

## 使用方法

在项目目录中运行：

~~~bash
uv run main.py
uv run main.py --no-prompts
uv run main.py --help
~~~

| 命令选项 | 行为 |
| --- | --- |
| 不加选项，或 `--prompts` | 下载媒体，为符合条件的文件补查生成参数，并写入 `metadata.json`。 |
| `--no-prompts` | 跳过来源对话补查，仍保存资源清单或本地缓存中已有的提示词和生成参数。 |

每次运行都会下载缺失或不完整的媒体，跳过已有完整文件，并更新 `metadata.json`。

不使用 uv 时，macOS 可运行 `python3 main.py`，Windows 可运行 `python main.py`，参数相同。部分帮助和状态消息目前使用中文。

### 参数

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `--cookies PATH` | 项目目录下的 `grok.com_cookies.txt` | Netscape 格式的 cookie 文件。 |
| `--dest PATH` | 项目目录下的 `output/` | 下载目标目录。 |
| `--ua TEXT` | 根据本机 Chrome 版本生成 | 导出 cookie 的浏览器的 User-Agent。 |
| `--workers N` | `6` | 媒体下载并发数，必须为正整数。 |
| `--prompts` / `--no-prompts` | `--prompts`（开启） | 控制资源清单和本地缓存均无生成参数时，是否从来源对话补查。 |

默认路径以脚本所在目录为基准，而非当前工作目录。自定义路径支持 `~`。

~~~bash
uv run main.py --cookies "/path/to/grok.com_cookies.txt" --dest "/path/to/archive" --workers 3
uv run main.py --ua "YOUR_BROWSER_USER_AGENT"
~~~

## 输出结构

~~~text
output/
├── video/          生成的视频
├── image/          生成的图片
├── uploads/        上传的参考素材
└── metadata.json   本地完整文件的索引
~~~

文件名格式为 `YYYYMMDD-HHMMSS_<资源ID前缀>.<扩展名>`，时间取资源的 UTC 创建时间。已有资源沿用索引中的文件名。新文件名里的 ID 前缀从八位开始。如果本地索引或本次清单中的其他资源已占用该文件名，就加长前缀。用完整 ID 仍有冲突时，再加数字后缀。时间和 ID 中除字母、数字、`_`、`-` 以外的字符会替换为 `_`。

程序优先根据 MIME 类型确定扩展名。若没有对应的扩展名，则沿用原文件名的扩展名，要求点号后有 1 至 10 个字母、数字或下划线。扩展名缺失或无效时使用 `.bin`。

每条元数据记录包含：

| 字段 | 含义 |
| --- | --- |
| `file` | 相对路径，在所有平台上统一使用 `/`。 |
| `id`、`mime`、`created` | 资源 ID、MIME 类型和创建时间。 |
| `size`、`w`、`h` | 接口提供的文件字节数、宽度和高度，缺失时可能为空或零。 |
| `genType`、`prompt`、`model`、`aspectRatio`、`duration`、`resolution` | 可获得的生成参数。 |

之前已记录、但 Grok 清单中不再出现的资源，只要本地文件仍通过原记录的大小检查，其元数据就会保留。只要文件仍符合索引条件，后续运行会复用已缓存的生成参数；本地文件缺失或不完整的旧记录不会保留。提示词以明文保存在 `metadata.json` 中，分享归档时请留意其中内容。

如果旧版本使用 `~/Downloads/grok-imagine`，可以将该目录移动为脚本旁的 `output/`，或继续通过 `--dest` 指向原目录。

## 提示词查询

资源清单和本地缓存均无生成参数时，脚本默认通过来源对话的 `response-node` 和 `load-responses` 接口，查找触发生成的用户消息。

- 仅查询本地文件完整、具有来源对话和回复 ID，且资源清单和本地缓存均未提供生成参数的生成资源。已有任何生成参数时，即使缺少提示词也不会补查。上传的参考素材不参与查询。
- 按对话合并请求，每段对话最多两个读取请求，同时最多处理三段对话。
- 遇到 HTTP 401、403 或 429 后停止后续查询，不重试这些请求；已在途的请求可能继续完成。已下载的文件和已查到的生成参数会保留。
- 对话已删除、无权访问，或 Grok 返回格式发生变化，都可能导致无法补全生成参数。

## 可靠性与限制

- 下载先写入 `.part` 文件，传输成功且大小检查通过后再改名。遇到暂时性错误或传输不完整时，单个文件最多尝试三次。HTTP 401、403 或 404 会将该文件标为失败，其余下载继续。重新运行会跳过完整文件，从头下载未完成的文件。
- 每次媒体传输最长一小时。如果传输速率连续 60 秒低于 1 KiB/s，也会中断该次尝试。
- 校验依据是字节数，不是内容哈希。接口未提供大小或返回零时，仅检查文件非空，无法确认内容是否完整。
- 同一清单中的重复资源 ID 会跳过；不同 ID 对应的相同内容不会按内容去重。缺少资源 ID、MIME 类型、创建时间或存储 key 的条目会被跳过并给出警告。
- 按 Ctrl+C 后，程序停止安排新请求和重试，等待在途请求完成或中断，再以状态码 130 退出。如果已进入下载阶段，退出前会清理本次传输未完成的 `.part` 文件，并将完整文件的元数据写入 `metadata.json`。强制结束进程可能会中断清理。
- 媒体下载有失败或资源清单不完整时，命令以状态 1 退出。提示词查询失败可能使媒体已成功归档，但生成参数不完整。
- 清单页遇到暂时性错误时，每页最多尝试六次。重试间隔从 5 秒逐步加长到 120 秒，服务器通过 `Retry-After` 要求等待更久时，以服务器为准。遇到 429 后，后续各页之间也会暂停。若分页格式异常、token 重复或重试耗尽，脚本会先下载并索引已列出的资源，再报告清单不完整。稍后重新运行即可补齐。

## 常见问题

| 现象 | 排查方法 |
| --- | --- |
| HTTP 401 / 403 | 重新导出 cookie，检查 `--ua`。Chrome 最近升级过时，先重启再导出。访问控制也可能拒绝请求。 |
| HTTP 429 | 资源清单页会自动等待重试。若仍提示清单不完整，请等待一段时间后再运行，已列出的资源会保留。如果媒体下载被限流，可降低 `--workers`。提示词查询另行限制为最多三段对话并发。 |
| HTTP 000 或 curl 错误 | 检查网络、curl 是否可用和代理设置。连接需要代理时，显式设置 `HTTPS_PROXY`。 |
| 无法读取 metadata.json | 先恢复或备份原文件再重建。脚本在访问 Grok 之前检查该文件；元数据不可读或格式无效时会中止，不覆盖原文件。 |
| cookie 路径包含 `=` | curl 会把含 `=` 的参数当作 cookie 内容而不是文件名。请移动或重命名 cookie 文件或其所在目录。 |
| 缺少提示词 | 检查本地文件是否完整、来源对话是否可访问。如果上次使用了 `--no-prompts`，可重新运行 `uv run main.py` 补查。 |
| Windows 重定向输出中的文字变成 `?` | 运行前设置 `PYTHONUTF8=1`。元数据始终使用 UTF-8 写入。 |

代理示例，请将端口改为本地代理的实际端口：

~~~bash
# macOS
export HTTPS_PROXY="http://127.0.0.1:7890"
uv run main.py
~~~

~~~powershell
# Windows PowerShell
$env:HTTPS_PROXY = "http://127.0.0.1:7890"
$env:PYTHONUTF8 = "1"
uv run main.py
~~~

## 开发

`main.py` 是入口，具体实现在 `download.py`。

当前项目版本为 **0.1.0**。离线测试使用模拟响应验证下载逻辑，不代表已验证 Grok 当前接口兼容性或账号资源的完整覆盖。

运行离线回归测试，无需 Grok 登录凭据：

~~~bash
uv run python -B -m unittest discover -s tests -v
~~~

GitHub Actions 会在 Windows 和 macOS 上使用 Python 3.13 运行这些离线检查，
并另外检查 Python 3.8 兼容性。测试不访问 Grok，也不需要账号 cookie。

发布前请检查暂存文件。仓库已忽略默认的 `output/` 目录、旧版 `downloads/` 目录与清单缓存、`*.part` 和 `*cookie*.txt`；自定义下载目录及 cookie 文件名可能需要额外的忽略规则。不要提交登录 cookie 或私人媒体。

## 许可证

[MIT](LICENSE)。
