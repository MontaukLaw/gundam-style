# 高达风格产品设计

一个用于 Codex 的外观设计技能。借鉴高达模型改装比赛的装甲分层、刻线和涂装手法，围绕产品真实的开合、握持、插接和承托方式设计外观。

![三抽收纳柜的重装版概念图](assets/cabinet.png)

上图是用 ImageGen 生成的概念示例。侧面护板固定在柜体上，左下角的蓝色嵌片随抽屉移动。制作前还需核对导轨行程、握持空间和装配间隙。

## 使用

安装后可以直接说「使用高达风格设计」，也可以用 `$gundam-style` 指定技能。

- 使用高达风格设计一个三抽收纳柜，保留平整台面，把装甲细节集中在拉手和侧板。
- 用高达风格改这款仪器外壳，保持安装孔和接口不动，只用一种材料打印。
- 给深绿色保温杯做低调的高达风格外观，只允许哑光印刷，保留大部分原色。

默认采用竞赛改装的细节密度。可以指定低调、量产机、重装或深色试作等方向。涉及 3D 打印时，技能要求检查开槽、沉孔和倒角后的净壁厚，任何壁厚均不得小于 1 mm。

## 安装到个人 Codex

仓库已公开，安装无需登录 GitHub。已安装的设备无需重复安装。使用以下命令需要先安装 Git，若目标目录已存在，请先核对本地版本。

**Windows PowerShell**

```powershell
$codexDir = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
$target = Join-Path $codexDir 'skills/gundam-style'
git clone https://github.com/MontaukLaw/gundam-style.git "$target"
```

**macOS 或 Linux**

```bash
git clone https://github.com/MontaukLaw/gundam-style.git "${CODEX_HOME:-$HOME/.codex}/skills/gundam-style"
```

没有安装 Git 也可以[下载 ZIP](https://github.com/MontaukLaw/gundam-style/archive/refs/heads/main.zip)。把解压后直接包含 `SKILL.md` 的文件夹改名为 `gundam-style`，放进用户主目录下的 `.codex/skills/`。若设置了 `CODEX_HOME`，则放进该目录下的 `skills/`。

在 Codex 新会话中输入 `$gundam-style` 检查是否可用。

## 设计资料

- [技能入口](SKILL.md)
- [造型、工艺与配色](references/form.md)
- [跨产品应用和设计检查](references/products.md)
- [比赛、作者制作记录和案例来源](references/sources.md)
