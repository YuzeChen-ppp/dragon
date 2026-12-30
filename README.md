<h1 align="center">dragon · Codex 宠物形象</h1>

<p align="center">
  <img src="preview/walk-right.gif" width="168" alt="小龙向右走">
  <img src="preview/idle-curtsy-idle.gif" width="168" alt="双手提起裙摆，闭眼屈膝致意">
  <img src="preview/walk-left.gif" width="168" alt="小龙向左走">
</p>

<p align="center">
  <strong>一只穿白色花裙的淡紫色小龙。</strong><br>
  等你写代码时，她会轻轻起伏、眨眨眼。走到你面前，再提起裙摆行个礼。
</p>

<p align="center">
  <a href="https://github.com/YuzeChen-ppp/dragon/raw/refs/heads/main/dragon.zip"><strong>下载 Codex 宠物包 · ZIP</strong></a>
  &nbsp; · &nbsp; <a href="preview/all.gif">看全部动作</a>
  &nbsp; · &nbsp; <a href="https://github.com/YuzeChen-ppp/dragon/raw/refs/heads/main/preview/dragon.mp4">下载演示视频 · MP4</a>
</p>

## 安装到 Codex

适用于支持本地自定义宠物的 Codex 客户端。安装包里只有配置文件和透明 PNG，无需运行脚本。

1. [下载 dragon.zip](https://github.com/YuzeChen-ppp/dragon/raw/refs/heads/main/dragon.zip) 并解压，找到直接包含 `pet.json` 和 `spritesheet.png` 的 **dragon** 文件夹。
2. 将这个文件夹放进下表对应的 `pets` 目录。如果目录不存在，可以手动创建。
3. 刷新 Codex 的宠物列表，或重启客户端，再选择 **dragon**。

| 系统 | 复制完成后，配置文件应在这里 |
| --- | --- |
| Windows | `%USERPROFILE%\.codex\pets\dragon\pet.json` |
| macOS / Linux | `~/.codex/pets/dragon/pet.json` |

如果设置了 `CODEX_HOME`，请使用 `$CODEX_HOME/pets/dragon/`。找不到宠物时，先检查解压后是否多嵌套了一层 `dragon` 文件夹。

## 动作细节

| 待机眨眼 | 挥手 | 环顾四周 · 扩展版 |
| :---: | :---: | :---: |
| ![待机](preview/idle.gif) | ![挥手](preview/waving.gif) | ![16 个视线方向](preview/look.gif) |

左右跑步的动作换成了小步行走，长发和裙摆跟着步子轻摆。原来的跳跃动作换成了提裙礼，双脚留在地面。动作的触发时机和播放速度由客户端控制。

- **[标准版](dragon/)** 包含 9 组动作、57 帧，按 [OpenAI 的 Codex 宠物格式](https://github.com/openai/skills/blob/main/skills/.curated/hatch-pet/references/codex-pet-contract.md) 打包。每帧为 192 × 208 像素，整张图为 1536 × 1872 像素。
- **[扩展版 PNG](extended/dragon-v2.png)** 包含相同的 9 组动作，另有正视帧和 16 个视线方向。整张图为 1536 × 2288 像素，供支持 11 行 V2 格式的客户端导入。上方的 ZIP 只包含标准版。

个人制作的非官方 Codex 宠物形象，动画使用 AI 辅助制作。
