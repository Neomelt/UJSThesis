# UJSThesis

江苏大学本科毕业设计（论文）LaTeX 模板，依据学校 2026 版通用格式规范（[`jiangsu-university-format-2026.doc`](docs/reference/jiangsu-university-format-2026.doc)）编写。

> **选哪种方式获取仓库？**
> - **写自己的毕业论文**：请点击右上角 **`Use this template -> Create a new repository`** 新建**私有（Private）**仓库。**不要直接 Fork 写论文**——GitHub 公开仓库的 Fork 无法设为私有，会导致个人信息与未答辩正文公开。
> - **参与模板开发 / 提交 PR**：正常 **Fork** 本仓库并在公开分支修改后提交 Pull Request 即可。

## 快速开始

### 方式一：让 AI 一键部署与写作（推荐）

使用 Claude Code、Codex、Cursor、Antigravity 等 AI 编程工具时，直接把下面这段提示词发给它，即可自动完成建仓、环境配置与初始化：

```text
请帮我基于 https://github.com/Neomelt/UJSThesis 搭建我的江苏大学本科毕业论文写作环境：

1. 基于该模板仓库新建我自己的私有项目（若本机已配置 gh CLI，直接用 gh repo create --template Neomelt/UJSThesis --private --clone 创建私有仓并克隆；否则引导我在 GitHub 点击「Use this template」建私有仓后再克隆），然后阅读 README.md、main.tex 和 Makefile。
2. 检查我当前电脑是否已安装 xelatex、biber、latexmk 和 make：
   - 若已安装，直接编译一次确认能正常生成 main.pdf；
   - 若未安装，按我的操作系统（Windows / macOS / Linux）帮我安装可用的 TeX Live 环境，或直接使用私有仓库自带的 GitHub Actions 自动编译 PDF。
3. 询问我的论文中文/英文题目、学院、专业班级、姓名、学号、指导教师姓名及职称，填入 main.tex（保持 style/ujsthesis.cls 原格式不动），重新编译检查封面与目录效果。
4. 后续协作时，正文统一写在 chapters/ 下、文献维护在 bib/references.bib、插图放在 figures/，每次重要修改后编译检查 PDF 是否有报错或未定义引用。
```

### 方式二：手动使用（本地编译 / GitHub Actions 云端编译）

先点击 `Use this template -> Create a new repository` 创建私有仓库并克隆到本地，再二选一编译：

- **本地编译**（需 TeX Live 2026+、`xelatex`、`biber`、`make`）：
  ```bash
  make                  # 编译生成 main.pdf（XeLaTeX + Biber）
  make ENGINE=lualatex  # 改用 LuaLaTeX 编译
  make wordcount        # 统计 chapters/ 下的中文字数与英文词数
  make clean            # 清理中间文件
  make cleanall         # 清理中间文件与 main.pdf
  ```
- **免装 TeX Live（GitHub Actions 自动编译）**：仓库自带 [`.github/workflows/build.yml`](.github/workflows/build.yml)，推送到自己的私有仓库后会自动编译，到 `Actions -> build` 页面下载 `ujsthesis-pdf` 即可拿到 `main.pdf`。

## 目录结构

```text
.
├── main.tex              # 主文档（封面元数据、摘要与章节入口）
├── ujsthesis.cls         # 根目录兼容入口（指向 style/ujsthesis.cls）
├── style/ujsthesis.cls   # 文档类实现（版式、字体、页眉页脚、参考文献样式）
├── chapters/             # 各章节正文、致谢与附录
├── bib/references.bib    # BibLaTeX 参考文献数据库
├── figures/              # 封面校徽/毛笔字与论文插图
├── scripts/wordcount.py  # 中英文字数统计脚本
├── .github/workflows/    # GitHub Actions 自动编译配置
├── Makefile              # 本地构建入口
└── latexmkrc             # latexmk 编译配置
```

## 写作顺序

1. 在 `main.tex` 中填写题目、学院、专业班级、学号、导师、日期、中英文摘要和关键词。
2. 在 `chapters/` 中替换示例章节；每章使用 `\chapter`，二、三级标题使用 `\section` 和 `\subsection`。
3. 在 `bib/references.bib` 中维护文献，正文通过 `\cite{key}` 引用，文后按 GB/T 7714-2015 顺序编码制自动生成参考文献列表。
4. 补充图表、公式与附录；提交前按学院当年的具体要求核对封面、页眉、页码、参考文献数量（学校通用要求一般不少于 15 篇、外文不少于 2 篇）以及打印效果。

## 排版与字体说明

- **已覆盖格式**：A4 页面、封面（内置官方校徽与毛笔字，可在 `main.tex` 中用 `\ujsemblem` / `\ujscalligraphy` 替换，详见 [`figures/README.md`](figures/README.md)）、原创性声明、中英文摘要、目录、三级章节编号、1.5 倍近似行距、页眉、罗马数字前置页码、阿拉伯数字正文页码、GB/T 7714-2015 参考文献、致谢与附录。
- **默认字体与 Windows 原生字体**：默认采用 TeX Live 自带的 Fandol 宋体/黑体与 TeX Gyre Termes，保证在 Linux、macOS 与 GitHub Actions 中开箱即用。若需与 Word 导出的 Windows 原生字体（宋体/黑体/楷体/仿宋/Times New Roman）保持一致，只需将 `simsun.ttc`、`simhei.ttf`、`simkai.ttf`、`simfang.ttf`、`times.ttf`、`timesbd.ttf`、`timesi.ttf`、`timesbi.ttf` 放入项目根目录 `fonts/`（已加入 `.gitignore`，不会提交到仓库、也不修改系统字体），模板会自动优先加载。
- **封面换行与标题控制**：若论文中文题目较长，可在 `main.tex` 中额外配置 `\ujscovertitle{第一行\\第二行}` 单独控制封面换行（例如上窄下宽布局），不影响摘要页的整行标题显示。
- **适用边界**：学院细则优先于本模板默认值；任务书、评阅表、签字盖章及装订等流程材料需按学院要求另行准备。参考规范说明见 [`docs/reference/README.md`](docs/reference/README.md)。

## 同步上游模板更新（进阶，可选）

如果希望后续能通过 `git merge` 同步本模板的格式修复，不要用 `Use this template`，改为先建一个空的私有仓库，再保留共同历史克隆：

```bash
git clone https://github.com/Neomelt/UJSThesis.git my-thesis
cd my-thesis
git remote rename origin template
git remote set-url --push template DISABLE
git remote add origin <你的私有仓库地址>
git push -u origin main
```

后续执行 `git fetch template && git merge template/main` 即可拉取模板更新。

## 致谢

项目目录组织与构建工作流参考了 [TongjiThesis](https://github.com/konichan-7/TongjiThesis)。
