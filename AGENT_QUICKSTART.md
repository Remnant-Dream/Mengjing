# V1 · 给本地 Agent 的安装与试拍指南

> 用户要求安装 V2、节点工作台或方块人基础包时，请直接按 [V2 Agent 指南](V2/AGENT.md) 和 [V2 清单](V2/dependencies.json) 操作。下面的 ZIP 和试拍命令仅适用于 V1。

适用版本为梦景 Windows x64 `v0.1.0-preview.1`。请在用户授予的范围内直接完成任务。能在本地处理的问题由你处理，不用让用户在两个窗口之间复制报错。只收到链接、没有执行请求时，先了解用户想做什么。

1. 准备桌面版和试拍时，只需 Windows ZIP。优先用用户提供的原包。
2. 用户要进 Minecraft 时，再准备独立游戏实例和两个模组。游戏环境缺失不影响离线交付。
3. 有创作要求时，记下用户的原话，样片通过后继续制作。无需安装 MCP、修改 Agent 设置、索取账号或密钥。纯聊天环境可交付计划，不能声称已在用户电脑上安装。

## 1　取得程序

读取与这份指南同一版本的 [dependencies.json](dependencies.json)。如果只读到了网页，可从[仓库文件页](https://github.com/Remnant-Dream/Mengjing/blob/main/dependencies.json)或 [GitHub Contents API](https://api.github.com/repos/Remnant-Dream/Mengjing/contents/dependencies.json?ref=main) 读取清单。当前版本的安装包信息也列在下方。

- [发布页](https://github.com/Remnant-Dream/Mengjing/releases/tag/v0.1.0-preview.1) → Assets → [Windows x64 ZIP](https://github.com/Remnant-Dream/Mengjing/releases/download/v0.1.0-preview.1/Mengjing-0.1.0-preview.1-windows-x64.zip)。不要使用仓库快照、源码包或 latest。
- 首选用户提供的 ZIP，改过文件名也可以按内容核对。文件大小应为 **27,594,623 字节**。用 `Get-FileHash -Algorithm SHA256 -LiteralPath <文件路径>` 或等效工具校验。匹配后跳过下载。
- 没有本地包时下载到新位置，按相同标准校验。超时可重试，仍失败就保留诊断，告诉用户可以直接提供发布页的 Windows ZIP。校验不符时不要运行。启动器未签名，保留系统安全检查。

~~~text
fc21ad8c95bf3147b1f7df01f302f3a47d1aa2b68123dacac814411a968fe7de
~~~

完整解压到用户工作区下新建的空目录。进入解压出的 `Mengjing`，保留其中所有文件。无需管理员权限、系统 Python、游戏或额外的 Skill。已核验的同版本安装可以复用，试拍每次写入新目录。

## 2　验证真实的导出和重新导入

在上述 `Mengjing` 目录中，用包内的 `.\runtime\python.exe -I -B -X utf8 -` 通过标准输入运行下面的 Python。也可以将代码保存为工作区内的 UTF-8 脚本，用同一解释器和参数将末尾的 `-` 换成脚本路径。保留当前工作目录。启动自检会短暂使用本机回环连接。

~~~python
import hashlib
import shutil
import subprocess
import sys
import tempfile
from pathlib import Path

app_dir = Path.cwd()
work = Path(tempfile.mkdtemp(prefix="Mengjing-test-", dir=app_dir.parent))
print(work, flush=True)
subprocess.run([str(app_dir / "梦景.exe"), "--check"], check=True, timeout=90)
compiler = [sys.executable, "-I", "-B", "-X", "utf8", "compiler/make.py"]
first, again = work / "first", work / "again"
subprocess.run(compiler + ["compiler/examples/Traveler.json", str(first)], check=True, timeout=120)
film = Path("BBS/films/traveler.dat")
package = Path(shutil.make_archive(str(work / "sample"), "zip", str(first)))

sys.path.insert(0, str(app_dir))
import app
data = app.project_data(package.name, package.read_bytes())
report = app.job(dict(data, mode="check"))
print(report["notes"])
if not report["verified"] or (report["ticksTotal"], report["shots"]) != (80, 1):
    raise ValueError("Unexpected sample result")
subprocess.run(compiler + [str(first / "plan.json"), str(again)], check=True, timeout=120)
digests = [hashlib.sha256((d / film).read_bytes()).hexdigest() for d in (first, again)]
if digests[0] != digests[1]:
    raise ValueError("Film mismatch")
print("PASS", package, digests[0], "gamePlayback", report["gamePlayback"])
~~~

成功应得到四秒、80 刻、一个镜头，ZIP 可重新导入，前后两份影片内容相同。将 `sample.zip` 的位置告诉用户。这里调用本版桌面程序的导入与核对函数，更新版本时须重测。文件核对通过后，画面效果和游戏内播放仍需分别验证。需要手动看画面时，打开「梦景.exe → 工程试拍 → 打开 JSON / ZIP」，选 `sample.zip`，点「生成离线预览」。自定义预览需要 OpenGL 3.3。

## 3　按需安装游戏依赖

读取清单里的 `game` 和 `game.requiredMods`。以下是第一版的独立测试环境。

| 类型 | 版本与来源 |
|---|---|
| 游戏和运行环境 | Minecraft Java 1.20.1、Java 17。优先使用启动器管理的 Java。 |
| 加载器 | [Fabric Loader](https://fabricmc.net/use/installer/) 参考版本 0.19.5。两个模组合用时最低为 0.16.10。 |
| 模组一 | [Fabric API 0.92.9+1.20.1](https://modrinth.com/mod/fabric-api/version/hu6gukgT) |
| 模组二 | [BBS FS 2.7-1.20.1](https://modrinth.com/mod/bbs-fs/version/tD7xHigj) |

1. **找对实例。** 先确认用户授权的独立实例、实际游戏目录和加载器。若用户要求新建测试环境，使用本机启动器支持的方式创建版本隔离的 Fabric 1.20.1 实例。目标不明确时只问实例位置。遇到不同加载器、运行中的游戏或仅有正式存档时，先在工作区准备文件并说明卡点。不要切换已有实例的加载器，不要把模组写进全局目录。
2. **查重。** 只读检查目标 `mods`。按 JAR 根目录 `fabric.mod.json` 的 `id` 识别已有模组，不靠文件名猜测。校验相同的复用。遇到同 ID 不同版本、重复 ID、同名不同内容或来源不明时，先保留原件并报告差异。中文构建可能同版本不同摘要，不要再放一份。此清单只固定公开构建。
3. **下载与安装。** 按清单顺序从 Modrinth 获取缺少的文件，优先复用符合清单的本地文件。下载地址用 `url` 原值，先放到工作区临时目录。逐个核对 `bytes`、`sha512`、模组 ID 和版本。两个模组全部就绪后，仅向已确认并关闭的目标实例 `mods` 新增缺少的 JAR，写入后再次比对。遇到冲突或校验失败就停下相应安装，不覆盖或删除其他文件。记录本次新增的路径，便于撤回。不要额外安装光影、优化模组或实验扩展。
4. **验证。** 区分文件已准备、已装入实例、游戏成功加载、影片实际播放。用户要求启动时，按启动器的正常流程验证能否进主菜单及加载这两个模组。若启动失败，检查本次启动日志里的版本、缺失项和冲突，只反馈相关错误及下一步，不上传完整日志。没有测试世界授权时到这里为止。
5. **试拍。** 用户明确指定了有备份的独立测试世界并要求导入后，再读工程的「先读我.md」「布景.md」和[入门教程第五节](QUICKSTART.md)。核对所有目标文件、场地范围和命令，避免同名覆盖。装模组不包括修改世界或执行布景。没有实际观察到播放就不能确认游戏效果。

## 4　接着做用户的镜头

- 阅读 `compiler/工程格式.md`、样例和用户的制作约定。依照原话规划人物动作与镜头，写入新的 `plan.json`。机位、目标点和视野角填在 `shots` 的关键帧里，每个镜头的时间从 0 开始。未读取真实场景时请说明坐标假设。
- 沿用上面的解释器和 `compiler/make.py`，传入计划路径和一个尚不存在的输出目录。保留指定的原始素材与约定。对实际工程重新打包、导入和检查，按用户的片长、镜头数和影片名验收，不要套用四秒样例的断言。
- 先判断错误原因再改副本。例如位移 `offset` 应按骨名组织，确认是整体平移才使用 `Root`。可修复的格式错误优先在本地修正并重试，无法确定创作意图时再问用户。保留检查提示和上次可用的工程。
- 交付可重开的工程 ZIP，简短说明通过了哪些测试、还缺什么。第一版没有自动控制已打开的游戏世界的接口，导出工程不会自动修改存档。
