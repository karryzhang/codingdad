# Coding Dad
## 项目名字的灵感来自另一位 coding dad 朋友
### 自己动手解决一些身边的小问题

---

## 📱 顺手推荐：[HiWord](https://hiword.ai)

同一个作者做的英语学习 App：别只背单词，把它说出口。把你今天真的遇到的英文——邮件、推文、菜单、会议——变成学、练、读、跟读、AI 对话五种练习，每天 10 分钟，把"我认识"练成"我会用"。Chrome 插件、iOS App、Web App 三端同账号同步，核心词汇免费，还有 KET / PET / IELTS / 商务英语等分级词库。感兴趣可以去 [hiword.ai](https://hiword.ai) 看看。

---

## ✨ 最新更新（由 OpenClaw AI 助理协作完成）

### 新增：小学 5 年级四则混合运算打印题库
- 页面：[`math/math-4digit-mixed-print.html`](https://karryzhang.github.io/codingdad/math/math-4digit-mixed-print.html)
- 定位：小学五年级练习，数字范围为 **1~4 位数**（不强制全 4 位）
- 支持题型：四则混合运算（+ / - / × / ÷），可选“标准混合”与“含括号混合”
- 打印规则：**每页 20 题**，适合线下纸质练习
- 教学友好：附带 **答案页打印**，题号与题目页一一对应，便于家长/老师批改

### 新增：PSLE 小学四、五年级 English Composition（含图片）
- 页面：[`english/psle-p4-p5-english-composition-with-images.html`](https://karryzhang.github.io/codingdad/english/psle-p4-p5-english-composition-with-images.html)
- 题量：P4 5题 + P5 5题（共10题）
- 题型：看图作文（每题包含三图情境 + 引导问题）
- 字数：建议每题 **150 words 以内**
- 标准：按 PSLE 导向（情节完整、语言准确、结尾有反思）

### 更新：PET 单词卡（Flashcard）学习系统升级
- 页面：[`english/flashcard.html`](https://karryzhang.github.io/codingdad/english/flashcard.html)
- 新能力：
  - SRS 间隔复习（忘了 / 模糊 / 记住了 / 很熟）
  - 学习阶段分层（新词、学习中、复习、已掌握）
  - 自动词典增强（音标、词性、例句）
  - 发音支持（在线音频 + 浏览器语音回退）
  - 连击、积分、等级与里程碑反馈
  - 键盘快捷键（空格翻卡，方向键作答，P 发音）

### 新增：Word Explorer（PET 核心词轻量记忆小游戏）
- 页面：[`game/word-explorer.html`](https://karryzhang.github.io/codingdad/game/word-explorer.html)
- 定位：适合 **10 岁+**，通过轻交互反复接触 PET 级核心词
- 特点：
  - 极简上手（打开即玩）
  - 兼容 PC / 手机浏览器
  - 卡通清爽配色，降低学习压力
  - 适合作为英语学习前的热身小游戏

> 本次功能设计、实现与排版优化由 **OpenClaw AI 助理** 协作完成。

---

## 数学练习页面（math/）
- [math/math.html](https://karryzhang.github.io/codingdad/math/math.html)：随机生成基础加减法题目（打印版）
- [math/math-multiplication.html](https://karryzhang.github.io/codingdad/math/math-multiplication.html)：随机生成 10 以内乘法题（打印版）
- [math/math-quest.html](https://karryzhang.github.io/codingdad/math/math-quest.html)：100 以内加减乘除法随机题（打印版）
- [math/math-4digit-mixed-print.html](https://karryzhang.github.io/codingdad/math/math-4digit-mixed-print.html)：四则混合运算打印题库

---

## 英语学习页面（english/）
- [english/flashcard.html](https://karryzhang.github.io/codingdad/english/flashcard.html)：英语单词闪卡（可继续扩展词库与难度）
- [english/psle-p4-p5-english-composition-with-images.html](https://karryzhang.github.io/codingdad/english/psle-p4-p5-english-composition-with-images.html)：PSLE 小学四、五年级 English Composition（含图片，10题）

## 游戏页面（game/）
- [game/word-explorer.html](https://karryzhang.github.io/codingdad/game/word-explorer.html)：PET 核心词轻量记忆小游戏（10岁+，PC/手机适配）
- 说明：当前版本保持简洁，便于快速上手；后续可迭代加入触控按钮、闯关反馈与词库分级

## 快速索引（推荐入口）
- [index.html](https://karryzhang.github.io/codingdad/index.html)：统一索引 math / english / game 资源入口
- [english/flashcard.html](https://karryzhang.github.io/codingdad/english/flashcard.html)：PET 单词卡（SRS 间隔复习 + 发音 + 音标词性）
- [game/word-explorer.html](https://karryzhang.github.io/codingdad/game/word-explorer.html)：PET 词汇互动挑战游戏

## 其他页面
- [poetry.html](https://karryzhang.github.io/codingdad/poetry.html)：还在设计中，唐诗 300 首背诵辅助程序（含拼音标注）
- [metronome.html](https://karryzhang.github.io/codingdad/metronome.html)：音乐练习节拍器，可设定频率与倒计时，每分钟提醒
