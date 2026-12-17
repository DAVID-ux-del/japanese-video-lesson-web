# Japanese Video Lesson Web

把日语教学视频整理成可离线打开的交互式学习网页。项目包含 TRAE Skill 指令、课程内容数据规范、网页模板和模板配套的整句真人音频。

## 功能

- 从教学视频提取日语句子、假名、罗马音和中文释义
- 按课程结构组织互动学习内容
- 支持汉字及片假名振假名
- 支持句子原声标准和慢速播放
- 支持为用户明确指定并授权的词条绑定点击原声
- 提供可直接复制给豆包的日语朗读提示词，默认全程使用同一位成年女生的声音，生成与音频后处理的默认倍速均为 1.3
- 支持独立生成 1 月到 12 月的朗读提示词，并明确 4、7、9 月的标准读法
- 支持搜索、章节筛选和掌握状态记录
- 适配桌面端和移动端
- 生成后可完全离线使用

## 项目结构

```text
.
├── SKILL.md
├── references/
│   └── content-schema.md
└── assets/
    ├── index.html
    └── audio/
        ├── sentences/
        └── words/
```

## 安装

将项目放入 TRAE Skills 目录：

```bash
git clone https://github.com/<your-account>/japanese-video-lesson-web.git
cp -R japanese-video-lesson-web ~/.trae-cn/skills/
```

重新打开 TRAE 后，在对话中要求把日语教学视频制作成互动学习网页即可触发。

## 运行要求

- macOS 或其他可运行常用命令行工具的系统
- `ffmpeg` 和 `ffprobe`
- 可提供单词级时间戳的日语语音识别工具
- 用于最终验证的现代浏览器

## 使用说明

Skill 会读取上传的课程视频，抽取画面和音频，整理课程数据，并以 `assets/index.html` 为模板生成新的离线课程文件夹。生成结果默认保存在 `~/Documents`。

模板配套音频仅用于模板预览。制作新课程时，应根据目标视频重新切分整句真人原声并替换模板内容。

## 许可

本仓库暂未附加开源许可证。除非另有书面授权，保留所有权利。
