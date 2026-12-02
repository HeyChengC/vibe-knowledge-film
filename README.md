<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.png">
  <img alt="vibe-knowledge-film" src="docs/assets/banner-light.png" width="100%">
</picture>

<br>

<h1>vibe-knowledge-film</h1>

<p>抖音上常见的 Vibe 知识大赏短片，用代码一帧一帧画出来。给一个选题或写好的文案，先看 30 秒样片，确认清楚再做全片。</p>

<p>
  <img src="https://img.shields.io/badge/worlds-%E5%A4%9C%E6%9B%B2%20C%20%C2%B7%20%E5%AF%93%E8%A8%80%20B-4338CA?style=flat-square" alt="Worlds C and B">
  <img src="https://img.shields.io/badge/engine-Canvas%20%2B%20Chrome%20%2B%20FFmpeg-16181D?style=flat-square" alt="Canvas Engine">
  <img src="https://img.shields.io/badge/agents-Claude%20Code%20%C2%B7%20Codex-4B505C?style=flat-square" alt="Agents">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-6B7280?style=flat-square" alt="MIT License"></a>
</p>

<p>
  <a href="#样片">样片</a> ·
  <a href="#两种画风">两种画风</a> ·
  <a href="#怎么工作">怎么工作</a> ·
  <a href="#安装">安装</a> ·
  <a href="#使用">使用</a> ·
  <a href="#目录">目录</a> ·
  <a href="#许可与联系">许可与联系</a>
</p>

</div>

---

你一定见过这种视频，最近抖音上很多，看完挺有收获。我拆了市面上几条爆款，总结出两种常用的画风，做成这个 skill。

原理不复杂：用 Canvas 和 JavaScript 把每一帧画出来，驱动本机浏览器一帧一帧截图，压成视频，再混上声音。字体全用开源的。说白了，就是用代码做这样一条片子。

---

## 样片

### 夜曲（`C`）：《折叠》

题目是蛋白质折叠，2024 年诺贝尔化学奖。从血管、红细胞一路推到一串氨基酸珠子，这里是开头 33 秒：

![折叠](examples/fold_C.gif)

### 寓言（`B`）：《鸽子的迷信》

一只鸽子怎么变得迷信，讲的是斯金纳 1948 年的实验。这里是开头 33 秒：

![鸽子的迷信](examples/pigeon_B.gif)

> 两段样片的代码、拼图、两版前后对照，以及复刻学习用的对照工程，见 [`examples/README.md`](examples/README.md)。

---

## 两种画风

| 代号 | 名字 | 适合讲什么 | 画面特点 |
| :---: | :--- | :--- | :--- |
| **`C`** | **夜曲** | 底层、难懂的知识（科学原理、机制） | 深色空间、连续缩放的摄影机、图形和点阵把抽象关系演出来 |
| **`B`** | **寓言** | 心理、行为这类逻辑 | 三层视差的插画舞台，角色用色块拼出来，把实验和故事直接演给观众看 |

---

## 怎么工作

直接把写好的文案或者一个选题丢给它。内容确认之后再动画面：

1. 按题目挑「夜曲」或「寓言」，写字幕稿，排分镜表。
2. 建一套代码工程，先给你一段 30 秒左右的样片和关键帧拼图。
3. 你确认画风和节奏没问题，再接着做全片。
4. 音效按画面事件自动配好，BGM 可以按需要自己加。

---

## 安装

把这个目录放到 Agent 的 skill 目录，文件夹名保持 `vibe-knowledge-film`（Claude Code 常见位置是 `~/.claude/skills/vibe-knowledge-film`）。也可以直接把仓库链接发给 Agent 让它装。

手动装（另外需要本机已安装的 **Google Chrome** 和 **ffmpeg**）：

```bash
git clone https://github.com/HeyChengC/vibe-knowledge-film.git ~/.claude/skills/vibe-knowledge-film
cd ~/.claude/skills/vibe-knowledge-film
pip install -r requirements.txt
python -m playwright install
python engine/get_fonts.py
```

字体是 SIL Open Font License，不放进仓库，所以要先跑一次 `get_fonts.py`。

---

## 使用

装好后在 Claude Code / Codex 里直接把选题或文案发给它就行。

手动建工程和预览（建在你自己的项目目录里，不要建在这个 skill 目录里）：

```bash
python scripts/new_film.py <工程目录> --world C   # --world 用 C（夜曲）或 B（寓言）
python engine/render.py <工程目录> --serve        # 浏览器预览
python engine/render.py <工程目录> --sheet 16     # 出关键帧拼图
```

完整命令和镜头写法见 [`references/engine.md`](references/engine.md)。

---

## 目录

| 位置 | 内容 |
| :--- | :--- |
| [`SKILL.md`](SKILL.md) | 交给 Agent 的完整流程 |
| [`engine/`](engine/) | Canvas 引擎（`vk.js`、`vk-kit.js`）、渲染脚本（`render.py`）、音效（`audio.py`）和下字体（`get_fonts.py`） |
| [`scripts/new_film.py`](scripts/new_film.py) | 建新片空工程 |
| [`references/`](references/) | 视觉语法、可视化原则、双画风说明、分镜和引擎文档 |
| [`examples/`](examples/) | 两段自己题目的样片（`fold_C`、`pigeon_B`）、两段学习对照（`info_C`、`stim_B`）和组件货架图 |

---

## 许可与联系

- 引擎、脚本和文档里的方法说明使用 [MIT 许可](LICENSE)。
- `references/analysis.md`、`references/prompts.md` 里按成片填好的 brief，以及 `examples/stim_B`、`info_C`，字幕和画面设计来自他人的短片，版权属于原作者。这两段是学习对照，不要当成自己的作品发布。
- 微信：`Yangdavee`（备注来意） · GitHub：[@HeyChengC](https://github.com/HeyChengC)
- 友情链接：[LINUX DO](https://linux.do/)
