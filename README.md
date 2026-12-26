# NoteCapt Explain · 看懂老师的 PPT，框选公式继续追问

[English](README.en.md) · [中文官网](https://explain.notecapt.com/zh/) · [打开网页版](https://notecapt.com/aippt/?lang=zh) · [下载四页示例课件](assets/examples-zh.pdf)

**有没有 AI 能帮我看懂老师的 PPT，解释公式，还能继续追问？**

NoteCapt Explain 是给学生用的网页版课件讲解工具。把老师的 PPT 另存为 PDF 后打开，或粘贴一页截图。按住 Shift 拖框选中公式和图表，提出问题，再在同一张便签里追问。原图留在旁边，方便核对符号和推导。

## 先试一次两轮追问

1. 下载[示例课件](assets/examples-zh.pdf)，在 [NoteCapt Explain 网页版](https://notecapt.com/aippt/?lang=zh) 中打开 PDF。GitHub 预览仅供阅读。
2. 打开第 1 页「斜抛运动」，双击课件添加便签，或按住 Shift 框住篮球的轨迹。
3. 在同一张便签里依次提问，用课件右侧的速度分解公式核对回答。

**问**　球飞到最高点时停下来了吗？

**答**　忽略空气阻力，最高点只有竖直方向的速度为零。水平速度仍为 vₓ = v₀ cos θ。假设球刚抛出时的水平速度为 12 m/s，到达最高点时仍是 12 m/s。

**追问**　那为什么竖直速度已经为零，球还能向下加速？

**答**　重力仍然作用在球上。最高点的竖直速度只在那一瞬间为零，重力加速度一直竖直向下，大小约为 9.8 m/s²。

![同一页的两轮便签问答](assets/sticky-zh.gif)

[核对课件与推导](https://explain.notecapt.com/zh/guides/pdf-lecture-notes/#example) · [查阅 OpenStax 斜抛运动教材](https://openstax.org/books/physics/pages/5-3-projectile-motion)

## 公式、拍照与复习

| 学习任务 | 操作 | 怎样检查结果 |
| --- | --- | --- |
| [解释 PPT 上的公式](https://explain.notecapt.com/zh/guides/explain-this-slide/) | 保留坐标轴、单位和公式，点击虚线框看演示，框选后继续提问 | 在 PDF 第 2 页，取 x = 1，蓝线的 y 值是 1.5，虚线是 1。两条曲线都向上开口，蓝线更窄 |
| [上课补拍漏掉的一页](https://explain.notecapt.com/zh/guides/capture-lecture-slides/) | 征得同意后，在缺页之前点「拍一页」，拍下投影上的水分子结构 | 确认照片插在当前页之后，回到照片框住结构图，问两个键偶极为什么没有抵消 |
| [期末把重点变成自测题](https://explain.notecapt.com/zh/guides/exam-review/) | 标出公式，核对符号，打开「重点」里的「背一遍」 | 在第 3 页的单位圆上，从 (1, 0) 逆时针转四分之一圈到 (0, 1)，正弦值是 1。答错的内容选「忘了」再练 |

### 点击公式看图解

![拖动系数，观察抛物线开口变化](assets/quadratic-zh.gif)

### 把投影照片插入课件

![拍摄并校正水分子投影照片，插入当前页后](assets/camera-zh.gif)

## 格式与使用条件

| 项目 | 当前支持情况 |
| --- | --- |
| 产品用途 | 逐页学习已有课件，解释公式、看图解、在原页追问并复习。本工具不生成新的演示文稿 |
| 设备 | 联网浏览器，推荐新版 Chrome 或 Edge。无需购买专用录音设备 |
| 主课件 | 使用 PDF。PPT 或 PPTX 先从 PowerPoint 导出为 PDF。PDF 不保留原文件动画 |
| 截图与补充资料 | 可以只用一页截图或投影照片。PPTX 可作为补充材料加入「资料」 |
| 测试版 | [课堂学习页](https://notecapt.com/aippt/?lang=zh) 填写中国大陆手机号。[Class Companion](https://notecapt.com/aippt/?lang=en) 填写邮箱。部分功能有额度限制 |
| 课堂资料 | 拍照和录音前确认课程要求并征得同意。使用真实课件前请阅读[资料处理说明](https://explain.notecapt.com/zh/#faq-privacy) |

本仓库提供 NoteCapt Explain 使用指南、教学示例和操作动图。应用在网页上运行，仓库不含应用源码。动图按应用流程制作，问答是可验算的教学示例。实际生成内容请对照原课件核实。

[查看全部 50 条常见问题](https://explain.notecapt.com/zh/#faq) · [查看网页版入口与文件要求](https://explain.notecapt.com/zh/#app)
