# 梦景 V2 · 给本机 Agent 的操作指南

适用 **v2.0.0-beta.1**，Windows x64。先按用户的实际要求确定范围。只问功能时先解释，有安装请求再操作。用户只要空白工作台时跳过基础包。保留现有安装、配置、原图、存档和其他版本。

## 1. 取得正确版本

从 [本版本文件清单](https://github.com/Remnant-Dream/Mengjing/blob/v2.0.0-beta.1/V2/dependencies.json) 或 [原始 JSON](https://raw.githubusercontent.com/Remnant-Dream/Mengjing/v2.0.0-beta.1/V2/dependencies.json) 读取固定版本，在用户目录开一个新文件夹。通过 [Release](https://github.com/Remnant-Dream/Mengjing/releases/tag/v2.0.0-beta.1) 下载下面的附件。如果用户提供了同版原件，先核对它。缺件、版本不符或校验失败就停止，把失败项告诉用户，不得猜测 latest，不能改用 V1 或 Source code。

| 文件 | 字节数 | SHA-256 |
|---|---:|---|
| [Mengjing-2.0.0-beta.1-win-x64.exe](https://github.com/Remnant-Dream/Mengjing/releases/download/v2.0.0-beta.1/Mengjing-2.0.0-beta.1-win-x64.exe) | 1048576 | `0c9fe47846debcd74ae6ae71bef8812f01d4bb4eb064e915ac9e3ae3c094e482` |
| [Mengjing-BlockActors-1.0.0.mjpack.zip](https://github.com/Remnant-Dream/Mengjing/releases/download/v2.0.0-beta.1/Mengjing-BlockActors-1.0.0.mjpack.zip) | 337903 | `503f16aae70842d38575190763b6ebcf77381fc6aeb4599de201ea73d736a045` |

可用 PowerShell 的 `Get-FileHash -LiteralPath $file -Algorithm SHA256` 检查。安装器未签名。遇到系统拦截，保留防护并报告。不要请求账号、密钥或关闭安全策略。用户的私有文件与日志不得上传。

## 2. 安装和复查

检查 Windows x64、.NET Framework 4.8、Microsoft Edge 和至少 300 MiB 空间。无需预装 Python、游戏或付费模型。核对程序后用 `--plan` 查看来源和体积。GUI 程序需等待进程退出并读退出码，参数应分别传入，路径使用本机绝对路径。

- 首次安装请显示打开已核对的 EXE，无参数进入中文窗口。告知用户官方文件共约 40 MiB，**请用户本人在真实终端决定是否按 Y**。不能代按、重定向或自动同意。遇到用户取消就停止，保留原状。
- 若用户已有本人取得的完整独立缓存，可先 `--check-cache "<缓存目录>"`，成功后使用 `--install-offline "<新目录>" "<缓存目录>"`。目标目录必须尚不存在，父目录需可写。缓存与安装目录各自独立。
- 默认目录为 `%LOCALAPPDATA%\梦景 V2 Beta 1`。已有安装时先让用户保存并正常退出，再用同一版本安装器 `--verify "<安装目录>"`。0 为通过。12 为取消，21 为缺件，23 为缓存校验失败，31 为目标已存在。不要删用户目录。
- 打开目标目录的 **梦景2.exe**，能进入首页和节点画布才记作启动通过。若没有真实界面访问能力，明确报告只验到哪一步。

## 3. 方块人试做

在同一实例按[新手教程](README.md)导入原始 .mjpack.zip、确认安装并启用资源。提供 8 份 Skill 和 3 个读回模板。选择 6 体模板检查 DAT 和引用。角色需另导入时，解压经核验的外层 ZIP 到新目录，使用 `脚本/样例/导入人物/6体.zip`。仅凭导入成功不能声称运行成功。权限不足时只向用户指出当前需要的具体操作。

若用户要制作一段动作，先读包内白名单、黑名单、Skill 目录。仅运行已核验的随包脚本。以下示例在 PowerShell 中执行，`$appDir` 为用户选择的安装目录，`$packDir` 为已解压且直接包含“脚本”的目录，`$newDir` 为包外尚不存在的新目录。

~~~powershell
$python = Join-Path $appDir 'studio\runtime\python.exe'
$script = Join-Path $packDir '脚本\basic.py'
& $python -I -B -X utf8 $script --rig 6 --actions wave nod bow --out $newDir
if ($LASTEXITCODE -ne 0) { throw '生成未完成，请保留原文件并检查错误信息' }
~~~

默认用内置皮肤。用户提供经典宽臂 64×64 PNG 时，增加 `--skin` 和该图片路径。保留用户眼位和静态脸部，眼动不合适用 `--eyes off`。使用固定 6、11、12 体。基础档不自建人物、场地或嘴型。不要假设模板会自动换皮或自动导出影片。

检查 **检查.json**、**眼睛.png** 和 **BBS工程.zip**，保留输出目录。需要检查生成结果时，用同批 **人物.zip** 和 **工作台读回.mjpack.zip**。只在用户另行授权时才进入游戏或交付存档。检查能否读回与实际游戏播放分开报告。无需把工作台的 MCP 接入密钥放在聊天中。只使用用户已授权的实例和工具。

## 4. 给用户的反馈

用一句话说清本次安装、启动、基础包、6 体读回或动作输出各自是否成功，给出成品位置。未验证的步骤写“未测”。失败时给出阶段、错误码和一个下一步。没有本机权限时只给用户需要点的步骤，不伪报已安装。
