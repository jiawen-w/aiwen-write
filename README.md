# aiwen-write

融合 [`oil-write`](https://github.com/oil-oil/oil-write) 的采访式起稿、[`oil-tone`](https://github.com/oil-oil/oil-tone) 的自然母语语感，以及个人在微信公众号、今日头条和 X 平台实测跑通的「算账式平视」写作与排版规范。

适合用来写有个人观点的长文、人物与行业深描、消费/公共治理稿、已有初稿去 AI 味润色，以及一稿多平台分发。

## 为什么做这个 Skill

直接让 AI 写文章，常见问题有两个：要么观点和例子都是编的，要么满屏「不是 X 而是 Y」「彻夜难眠」「撕开遮羞布」一类的模板味。

`aiwen-write` 把写作拆成两套可自动切换的工作流，并把手机端排版与核查红线写死：

- **模式 A（从零写观点/复盘）**：吸收 `oil-write`，每轮只追问 1–2 个问题挖出作者真实经历与判断，逐字记底稿，先定一句话主心骨和大纲，缺口处由作者复述后再成文。
- **模式 B（热点深描/润色初稿）**：吸收 `oil-tone`，先核对一手来源与原链接，按「反差事实 → 纵深拆解 → 反转与客观边界 → 克制收尾」展开，保留自然母语语序，清理直译腔、营销腔和空洞对仗。
- **内置实测标题公式与排版红线**：
  - 两套跑出真实流量的标题结构（数字反差设问款 / 克制三词特稿款）；
  - 总字数 ≤ 3000 字、手机端每段 ≤ 88 字、无列表、无破折号、无序号小标题、人物原话独立引用块；
  - 图文核验规范（不重复截图、不连续静态截图、有视频优先转 GIF、配 21:9 横幅封面）；
  - 支持一稿衍生为公众号长文、今日头条社科稿、X 连发 Thread 和 9:16 竖屏口播稿。

## 安装

**方式一：直接发给你的 AI Agent**

```text
请帮我安装这个 Skill：https://github.com/jiawen-w/aiwen-write
```

**方式二：命令行安装**

```bash
npx skills add jiawen-w/aiwen-write
```

**方式三：手动复制**

```bash
git clone https://github.com/jiawen-w/aiwen-write.git
cp -R aiwen-write/skills/aiwen-write ~/.agents/skills/aiwen-write
```

## 使用示例

```text
用 aiwen-write 采访我，写一篇关于 XXX 的公众号长文。
```

```text
用 aiwen-write 帮我润色这篇初稿，去掉 AI 味，再顺手拆成一条 X Thread。
```

## 致谢

本 Skill 的采访流程与母语润色理念深受 [oil-oil/oil-write](https://github.com/oil-oil/oil-write) 与 [oil-oil/oil-tone](https://github.com/oil-oil/oil-tone) 启发，在此致谢。
