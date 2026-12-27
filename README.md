# 教师备课 Skills

校对讲义并生成导入包、把一道题做成逐步揭晓的互动课件，或把已有 PPTX 转成 H5。选下面一段，连同链接一起复制给 AI 即可。三份 Skill 都是独立的 Markdown 文档，无需安装。

- [ ] 使用能读取网页的 AI。需要核对原稿时，选能读取对应附件的工具。
- [ ] 只提供获准分享的材料，发送前移除个人信息。公开链接只包含操作说明。

## 复制给 AI

### [讲义上传与校对](import/SKILL.md)

```text
请按这个 Skill 校对随附的 Word 讲义，生成可下载的 .handout.zip 导入包，列出需复核的位置。
https://iheroing.github.io/teacher-handout-skills/import/SKILL.html
```

导入包包含教师原稿，请妥善保管。教研员用本人账号登录讲义库，从书架点「上传讲义」。

1. 新书点「新建讲义」，填写「书名」和「学科」，勾选「使用 Skill 导入包」，点「新建并上传」。已有讲义或草稿，找到对应的书，点「上传 Skill 导入包」。
2. 在「Skill 导入包」选择下载的文件，核对书名和分章方式后点「解析导入包」。检查章节、配图和更新说明。
3. 教研员新建的讲义，首版点「保存草稿并预览」。核对无误后选好复核人，勾选确认项，点「提交复核」。管理员审核通过后，首版自动上线，按本书的读者范围和开放章节设置提供阅读。

中途退出后，在「上传讲义」找到书名，点「继续送审」，从「已存草稿」选择对应版本。已有讲义若显示「生成发布预览」，沿用该书的复核与发布设置。

### [互动 H5 创作](h5/SKILL.md)

```text
请按这个 Skill 把这道语句排序题做成单文件 H5，先让学生选，再用翻页笔逐步圈出指代线索，最后揭晓答案。
https://iheroing.github.io/teacher-handout-skills/h5/SKILL.html
```

### [PPTX 转 H5](pptx/SKILL.md)

```text
请按这个 Skill 把随附 PPTX 的第 5–8 页转成 H5，保留原版式和单击顺序，讲者备注只给老师看。
https://iheroing.github.io/teacher-handout-skills/pptx/SKILL.html
```

## 常见问题

| 遇到的情况 | 怎么处理 |
| --- | --- |
| AI 打不开链接 | 点击上方对应标题，下载 `SKILL.md` 作为附件，或将全文粘贴到对话里。 |
| AI 无法生成导入包 | 保留校对建议，本人按原稿类型选择「上传 Word（.docx）」「飞书云文档」或「JSON 文件」。 |
| AI 读不到题图或备注 | 补充获准使用的原页截图或备注文字，让 AI 标出仍无法核实的内容。 |
| 试讲时工具栏挡住题目 | 将工具栏分别停靠在顶部和底部，截取被挡住的一步，让 AI 调整位置。 |

上课前对照原稿试讲一次。检查学生屏是否提前显示答案，拖动视频进度条是否误翻页，离开页面后声音是否停止。

## 可选安装

常用支持 Skills 的本地 AI 工具时，可以通过 [Skills CLI](https://github.com/vercel-labs/skills) 安装。

1. 安装 [Node.js LTS](https://nodejs.org/)，在终端运行 `npx --version` 确认能显示版本号。
2. 运行 `npx skills add iheroing/teacher-handout-skills`，按提示选择所需 Skill 和目标工具。
3. 在目标工具的技能列表里核对所选名称。讲义上传与校对为 `teacher-handout-import-check`，互动创作为 `teacher-handout-courseware-h5`，PPTX 转换为 `teacher-handout-pptx-to-h5`。
