---
name: teacher-handout-courseware-h5
description: 为教师版讲义平台创作单文件自包含互动 H5 课件（16:9 大屏步进推演）与随堂互动教学小游戏/工具（手机+大屏自适应）。强调先定教学结构与互动机制、语义色绑定、零外联沙箱兼容与翻页笔友好。
---

# 教师版讲义共创 H5 创作规范

## 一、核对讲义和题目

1. 对照获准使用的原稿，核对共用材料、题干、选项、图表、单位、答案与解析。讲解最多摘录前四段，小节最多摘录前六段，还需核对原稿。缺图、缺表或题面不全时，列出缺项，请老师补充获准使用的原始素材。补齐前跳过该题，不要倒推选项或编造答案。
2. 先找学生容易判断错的一步，再设计老师的提问和学生的动作。语句排序可先排除不能做首句的句子，再圈出指代线索。资料分析可先判断分母，再核对表格中的时期与单位。面试可先留作答时间，再用追问引出评分点。
3. 同一概念在文字、图表和不同步骤中保持同色。投影正文 ≥ 25px，讲师口播词写入 notes。图形推理保留完整题图、问号和选项，另画推演过程。

## 二、确认讲法

先用 6 行以内说明教学目标、老师第一问、学生怎样判断和如何验证。讲法已确定时直接制作。
- 大屏课件按题干、线索、拆解、结论逐步揭示。逐步写清老师问什么、学生看到什么、下次按键出现什么。
- 手机互动先由学生选择或操作，再给反馈。提供重试和重置，用 390px 竖屏及投影大屏各走一遍。

## 三、平台放映要求

- **单文件自包含**：全部 HTML / CSS / JS / SVG 内联在单个 `.html` 文件内，体积 ≤ 4MB（建议 < 1.5MB）。
- **零外联 CSP**：运行在 `default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data: blob:; font-src data:; media-src data: blob:; connect-src 'none'; frame-src 'none';` 下。**严禁任何外部 CDN、Google Fonts、外链脚本、外链图片或接口请求**。
- **违禁标签**：严禁 `<iframe>`、`<object>`、`<embed>`、`<base>`。
- **禁用浏览器存储与原生弹窗**：沙箱 `srcdoc` 为不透明源且禁弹窗，**严禁调用 `localStorage` / `sessionStorage` / `document.cookie`**（会抛 `SecurityError`），**严禁 `alert()` / `confirm()` / `prompt()`**（会被静默拦截，请用页内轻提示）。
- 大屏使用平台通用工具栏，不要重复绘制翻页、板书、激光笔、黑屏、计时器、双屏和水印。嵌入时由平台接管键盘和空白区点击，左侧三分之一后退，其余前进。翻页笔每按一次只推进一步。
- 验证工具栏顶部和底部停靠、展开与收起。以 1366×768 投影映射到 1600×900 为例，重点内容避开 y=9–63 和 y=837–891。右上倒计时共创约占 x=1340–1540、y=38–89，官方约占 x=1148–1348、y=46–97。长阶段名、窄屏和触控模式另测。
- 按钮用 button，拖动区和音视频外层加 data-interactive，如 <div data-interactive><video controls playsinline></video></div>。只内嵌获准使用的媒体。点击播放、拖进度条不能误翻页。离页或退回媒体出现前，在 sync 中调用 pause()。
- 试讲时用画笔书写、撤销、开启激光笔，再切回指针操作课件，核对题面位置、翻页和点击。黑屏、白板与双屏分别检查声音和播放进度。
- 按 i、s 和答案显隐重建每一步的画面，独立打开时支持方向键和 PageDown / PageUp。
- **本地独立可运行**：当 `window.parent === window`（老师在本地双击打开）时也能完整操作与预览。

## 接入平台的「隐藏答案解析」（大屏课件）
- 不要自制答案开关。平台勾选隐藏后会跳过答案步骤，并把本页答案单独显示在讲者视图。取消隐藏后，老师按翻页键逐步讲解。
- 每页先展示题干、选项和材料，把正确选项高亮、答案、解析、评分点及泄露结论的图示全部放在最后连续几步。独立解析页和复述答案的小结页也要处理，第 0 步保留原题或不泄题的标题。
- 以上各页必须在 getManifest() 的对应项增加 answerFrom 和 answer。answerFrom 是首次出现答案的步数（整数，1 至 steps），answer 是供讲者查看的原文纯文本字符串，包含正确答案和完整解析。普通知识页省略这两个字段，不要把答案混进 notes。
- 示例：{index:1,pageId:"p2",title:"例题",steps:2,answerFrom:1,answer:"正确选项及原稿解析",notes:["先请学生作答"]}。示例文字请换成该页实际内容。
- 所有答案区域的外层元素加 data-cw-answer 属性。sync({i,s,hideAnswers}) 收到 hideAnswers 为真或 s 小于 answerFrom 时，立即隐藏全部答案并清除高亮。同一步切换隐藏也要重绘。禁止点击抢先揭晓。试讲顺序为隐藏、讲者核对、揭示、回退、再次隐藏。

## 四、接入示例

清单最多 200 页，每页最多 50 步。pageId 唯一，使用 1–32 位英文字母、数字、点、下划线或短横线。notes 最多 20 段，每段 400 字以内。answer 为不超过 8000 字的纯文本。超限时先和老师确认如何拆分。实现示例中的 render，首次显示第 1 页第 0 步。sync 接收平台指令时只重绘，主动点击页内控件改变进度时才调用监听函数并传入 {i,s}。独立打开时等比缩放，实现方向键和 PageDown、PageUp 前进和回退。

### 形态 A：大屏互动课件（1600×900，默认）

```html
<script>
(function () {
  var STEPS = [
    { pageId: 'p1', title: '开场冲突', kicker: '引入', steps: 1, notes: ['口播：先请同学看这个场景，30 秒思考怎么破题'] },
    { pageId: 'p2', title: '核心骨架', kicker: '拆解', steps: 2, notes: ['口播：第一步抓主矛盾，第二步给落地方案'] }
  ];
  var state = { i: 0, s: 0 }, listeners = [];
  function render(i, s, hideAnswers) {
    var page = STEPS[i];
    var reveal = !hideAnswers && Number.isInteger(page.answerFrom) && s >= page.answerFrom;
    if (state.i !== i || s < state.s) {
      document.querySelectorAll('video,audio').forEach(function (el) { el.pause(); });
    }
    state = { i: i, s: s };
    // 在这里根据 i、s 重绘题面，用 reveal 控制答案和高亮，暂停所有本步已隐藏的媒体。
  }
  window.__COURSEWARE_STAGE__ = {
    getManifest: function () { return STEPS.map(function (p, idx) { return Object.assign({ index: idx }, p); }); },
    sync: function (pos) { render(Number(pos.i) || 0, Number(pos.s) || 0, pos.hideAnswers); },
    onState: function (cb) { listeners.push(cb); }
  };
  render(0, 0);
})();
</script>
```

### 形态 B：随堂互动工具 / 教学小游戏（手机 + 平板 + 大屏自适应）

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="cw-mode" content="responsive">
```

## 五、交付前自查清单

- [ ] 无任何 `http://` / `https://` 外链资源，断网双击本地文件可完整运行
- [ ] 无 `localStorage` / `sessionStorage` / `alert` / `confirm` / `prompt`
- [ ] 大屏课件正文字号 ≥ 25px，无文字超出 `1600×900` 舞台或遮挡
- [ ] 对照原稿检查题干、选项、图表和答案。回退、跳步和同一步切换隐藏后，核对学生屏与讲者备注
- [ ] 上下停靠与计时器不遮挡，书写后切回指针可操作，拖动视频不翻页，离开页面无残留声音
- [ ] 响应式工具在 390px 手机竖屏和 1600×900 大屏下均无横向溢出，主按钮 ≥ 44×44px
