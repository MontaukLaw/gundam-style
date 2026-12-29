# ID 设计风格 · Industrial Design Styles

三套可独立安装的 Codex 工业设计技能。可以从原图、模型或尺寸约束开始做外观改款，也可以直接构思新品。每个目录都带有设计方法、应用案例、概念图和资料来源。

| 设计风格 | 适合解决的问题 | 调用方式 |
| --- | --- | --- |
| [高达](gundam-style/SKILL.md) | 怎样用装甲分层、分件和涂装突出开合与握持位置？ | `$gundam-style` |
| [包豪斯](bauhaus-style/SKILL.md) | 怎样通过几何比例、材料和留白，让人一眼看懂用途？ | `$bauhaus-style` |
| [Nothing](nothing-style/SKILL.md) | 哪些内部部件值得展示，哪些操作需要触觉或状态反馈？ | `$nothing-style` |

## 同一台控制器，两种设计

两台音量控制器采用相同的面板尺寸和孔位，旋钮、按键、白色静音灯及两枚螺钉的位置不变。图中均处于静音状态。

| [包豪斯 · 设计过程](bauhaus-style/references/design.md) | [Nothing · 设计过程](nothing-style/references/design.md) |
| --- | --- |
| ![包豪斯版音量控制器](bauhaus-style/assets/controller.png) | ![Nothing 版音量控制器](nothing-style/assets/controller.png) |
| 用大蓝圆和小朱红圆区分旋转与按压。放射刻度围绕旋钮，两组控件之间留白。 | 透过烟灰色面板能看到旋钮的安装环。按键和灯共用一块内托板，朱红短线只标记当前位置。 |

## 高达风格的三抽收纳柜

![高达风格三抽收纳柜重装版概念图](gundam-style/assets/cabinet.png)

侧面护板固定在柜体上，蓝色嵌片随抽屉移动。设计时先让出握持和抽拉空间，再决定装甲覆盖哪些部位。详见[造型与工艺](gundam-style/references/form.md)、[跨产品案例](gundam-style/references/products.md)及[比赛和制作资料](gundam-style/references/sources.md)。

控制器采用原创矢量示意，收纳柜为 ImageGen 生成的概念图。制作前需按实物复核结构与间隙。三套技能对 3D 打印件都要求检查孔槽、沉孔、倒角和筋根加工后的剩余壁厚，任何壁厚不得小于 1 mm。

## 安装到个人 Codex

[下载 ZIP](https://github.com/MontaukLaw/industrial-design-styles/archive/refs/heads/main.zip) 并解压，按需复制 `gundam-style`、`bauhaus-style`、`nothing-style` 文件夹到用户主目录的 `.codex/skills/`。若设置了 `CODEX_HOME`，则复制到该目录下的 `skills/`。每个风格目录内应直接包含 `SKILL.md`。

使用 Git 时，在技能目录以外的工作区运行以下命令。安装示例会跳过已存在的同名目录。

**Windows PowerShell**

```powershell
git clone https://github.com/MontaukLaw/industrial-design-styles.git
$codexDir = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
$dest = Join-Path $codexDir 'skills'
New-Item -ItemType Directory -Path $dest -Force | Out-Null
foreach ($name in 'gundam-style','bauhaus-style','nothing-style') {
    $source = Join-Path 'industrial-design-styles' $name
    if ((Test-Path -LiteralPath "$source/SKILL.md") -and !(Test-Path -LiteralPath (Join-Path $dest $name))) {
        Copy-Item -LiteralPath $source -Destination $dest -Recurse
    }
}
```

**macOS 或 Linux**

```bash
git clone https://github.com/MontaukLaw/industrial-design-styles.git
dest="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$dest"
for name in gundam-style bauhaus-style nothing-style; do
  if [ -f "industrial-design-styles/$name/SKILL.md" ] && [ ! -e "$dest/$name" ]; then
    cp -R "industrial-design-styles/$name" "$dest/"
  fi
done
```

**从旧版迁移。** 旧仓库名为 `MontaukLaw/gundam-style`，本次调整保留了高达技能的文件内容与调用名。已单独安装的高达技能可以继续使用。若曾把整个旧仓库直接克隆到 `skills/gundam-style`，请先备份本地改动，把旧克隆移到技能目录之外，再按上面的方法安装。最终路径应为 `skills/gundam-style/SKILL.md`，避免多嵌套一层目录。

## 试一试

在 Codex 新会话里输入技能名，补上要保留的功能、工艺限制和预期交付物。

- `$gundam-style` 设计一个三抽收纳柜，保留平整台面，把装甲细节集中在拉手和侧板。
- `$bauhaus-style` 改这台测量仪的前面板，孔位固定，只用黑色丝印区分读数区与操作区。
- `$nothing-style` 设计一款单色、无灯的工具架，用套合关系和表面纹理突出工具归位的位置。

想比较三种做法时，可以给出同一份尺寸和功能要求，分别指定三套技能出方案。
