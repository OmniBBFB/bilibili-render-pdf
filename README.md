# bilibili-render-pdf

将 Bilibili 讲座、课程或技术视频整理成中文图文讲义，同时生成可编辑的 LaTeX 源文件和 PDF。讲义使用视频原封面，按讲解需要选取关键帧，并在插图所在页标注视频时间区间。

Forked from [`wdkns-skills:bilibili-render-pdf`](https://github.com/wdkns/wdkns-skills/tree/39f1a04c46e1d0d70f6b71a8fcf079b305a632b9/skills/bilibili-render-pdf)。

## 安装与使用

在仓库根目录运行以下命令，将技能安装到本机 Codex 技能目录。再次执行可更新已安装的副本。

```sh
mkdir -p ~/.codex/skills/bilibili-render-pdf
cp -R SKILL.md agents assets ~/.codex/skills/bilibili-render-pdf/
```

在 Codex 中可以直接用 BV 号调用，例如：

```text
$bilibili-render-pdf BV1ZxiWBJEne 生成中文讲义和 PDF，放在 ~/outputs
```

视频获取和抽帧使用 yt-dlp 与 FFmpeg，排版使用支持 CTeX 的 XeLaTeX。需要语音转写时使用 Whisper。

## 个性化模板

- 正文使用小四字号、A4 纸和 20 mm 页边距。西文使用 Latin Modern Roman，中文优先使用系统宋体和黑体，缺少相应字体时回退到 Fandol。
- 正文页脚可以返回目录。数学笔记提供定义、例题、证明和思考等环境。代码块采用四边单线框、左侧行号和下方标题。
- 封面署名格式为 `OmniBBFB & 实际撰写模型名`。模板中的 `\notemodel` 由生成讲义的模型填写。

生成流程见 [SKILL.md](SKILL.md)，排版设置见 [LaTeX 模板](assets/notes-template.tex)。

## 许可证

沿用上游仓库的 [GNU GPL v3 许可证](LICENSE)。
