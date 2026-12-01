# AI 初级工作上手知识体系（新手友好版）

> 覆盖：AI 初级工作全景 / 标注与清洗难在哪 / 数据集与标注类型 / 数据清洗实操（pandas、近似去重、脱敏）/ 标注规范与工具（Label Studio、doccano）/ 模型预标注 + 人工校准 / 质检（一致性 Kappa、金标、抽检）/ 评测集与坏例回流 / 知识库整理 / 从零到产出 SOP（Windows 与 macOS）/ 报错排查 / 速查表 / 学习路线
> 阅读方式：每个概念先讲"是什么（带比喻）"，再讲"为什么需要它"，最后讲"怎么用 / 怎么排查"。专业名词首次出现均做中英对照，并给一句大白话。
> 信息核验日期：2026-12-02（Label Studio 与 doccano 的安装命令、DeepSeek JSON Output 规则、两项国家政策原文、LIMA 论文、macOS 报错的处理命令均已核对官方或权威页面；价格等动态信息以官方页面为准，文末附链接）。
> 项目背景见《车务 Agent 项目总览与路线图》；评估与观测的工程侧见《Agent 服务核心设计与实现知识体系》第十章；知识库 RAG 见《业务 API 工具化对接知识体系》第五章。

---

## 目录

- [0. 先用一组比喻建立全局](#0-先用一组比喻建立全局)
- [一、AI 初级工作全景：哪些活可以接](#一ai-初级工作全景哪些活可以接)
- [二、数据集长什么样：三种用途与标注类型](#二数据集长什么样三种用途与标注类型)
- [三、数据清洗](#三数据清洗)
- [四、数据标注](#四数据标注)
- [五、质检：怎么知道标得对](#五质检怎么知道标得对)
- [六、评测集与坏例分析](#六评测集与坏例分析)
- [七、知识库整理](#七知识库整理)
- [八、实操全流程（SOP）：从一堆原始数据到可用数据集](#八实操全流程sop从一堆原始数据到可用数据集)
- [九、常见报错与排查](#九常见报错与排查)
- [十、高频速查表](#十高频速查表)
- [十一、学习路线：这个体系要懂哪些知识](#十一学习路线这个体系要懂哪些知识)
- [附录：实操入口地图](#附录实操入口地图)
- [官方与参考链接](#官方与参考链接)

---

## 0. 先用一组比喻建立全局

把 AI 团队想成一个出版社：模型是学生，数据是教材。初级工作的核心就是编教材。

| 技术概念 | 英文 | 比喻 | 一句话职责 |
|---|---|---|---|
| 训练数据 | Training Data | 学生的教材和习题册 | 模型从中学到知识和答题方式 |
| 数据清洗 | Data Cleaning | 教材校对：撕重复页、补缺页、去掉广告页 | 把脏乱数据变成能用的数据 |
| 去重 | Deduplication | 撕掉印重了的页 | 完全相同或说法几乎一样的只留一条 |
| 脱敏 | PII Masking / Desensitization | 把身份证号打码 | 把手机号、车牌等个人信息替换掉 |
| 数据标注 | Data Annotation | 给习题写标准答案、给课文划重点 | 给每条数据加上"正确答案" |
| 标注规范 | Annotation Guideline | 阅卷标准 | 规定什么情况算哪个标签 |
| 标注者间一致性 | Inter-Annotator Agreement（IAA） | 两位老师阅卷打分是否一致 | 衡量规范和人是否靠谱 |
| Kappa 系数 | Cohen's Kappa | 扣掉"瞎蒙也能一致"之后的一致性 | 一致性的量化分数 |
| 金标准数据 | Golden Set / Gold Standard | 混在卷子里的已知答案题 | 悄悄考标注员有没有认真标 |
| 预标注 | Pre-labeling | 老师先打草稿，人只改错处 | 模型先标，人工校准 |
| 评测集 | Evaluation Set | 模拟考卷 | 衡量 Agent 改版后是变好还是变差 |
| 坏例 | Bad Case | 错题本 | 线上答错的题收回来继续改 |
| 切块 | Chunking | 把一本资料册拆成一张张卡片 | 知识库文档拆成能被检索的小段 |

串起来就是一句话：**原始数据经过清洗和标注变成数据集，数据集一方面变成考卷（评测集）去考模型，另一方面变成资料柜（知识库）给模型查；模型答错的题再记进错题本，回流到下一轮清洗和标注。**

---

## 一、AI 初级工作全景：哪些活可以接

### 1.1 数据流水线上的岗位

AI 应用的效果，大头取决于喂给它的数据。这条流水线长这样：

```
原始数据 ─► 清洗 ─► 标注 ─► 质检 ─► 数据集 ─► 评测集 / 知识库 / 训练
   ▲                                                           │
   └────────────── 坏例回流（线上答错的题再进来） ◄────────────────┘
```

能接的活，以及它们在车务项目里的落点：

| 工作 | 具体做什么 | 上手难度 | 做好的难点 | 在车务项目里的落点 |
|---|---|---|---|---|
| 数据收集与整理 | 把客服记录、用户问法、故障知识文档汇总成统一的 CSV / JSON | 低 | 各来源的字段口径要统一 | 汇总历史客服问题与 OBD 故障码资料 |
| 数据清洗 | 去重、去空、去乱码、去低质、脱敏 | 低到中 | "几乎一样"怎么判、脱敏脱到什么程度 | 用户问法清洗后才进评测集 |
| 数据标注 | 打标签、写标准答案、框出关键片段 | 上手低 | 边界情形靠规范说话 | 给问法标意图、给故障码写标准解读 |
| 质检 | 算一致性、抽检、埋金标 | 中 | 抽多少、阈值定多少 | 标注结果的验收环节 |
| 评测集建设 | 写用例、写期望行为、跑回归 | 中 | 用例要贴近真实问法 | Agent 篇 10.2 的回归用例集 |
| 坏例分析 | 把线上答错的对话归类、找原因 | 中 | 要分清是数据、prompt 还是工具的问题 | 总览 M4 的 prompt 迭代机制 |
| 知识库整理 | 文档清洗、切块、写问答对 | 中 | 块切多大、信息别切断 | 后端篇五的故障知识库 |
| 模型辅助标注 | 用大模型先标一遍，人只校对 | 中 | 会调 API、会写提示词 | 用 DeepSeek 给意图预标注 |

建议的接单顺序：先做清洗和标注，这两样是其他工作的地基；顺手把质检流程带上；熟悉业务之后再接评测集、坏例分析和知识库。

### 1.2 数据标注和数据清洗到底简不简单

操作简单，做好不简单。拆成三层看：

| 层次 | 包含什么 | 难度 | 靠什么 |
|---|---|---|---|
| 操作层 | 跑脚本去重、在工具里点标签 | 低，照着文档就能做 | 熟悉工具 |
| 判断层 | "发动机灯亮了还能开吗"算查故障还是解读故障？ | 中 | 写清楚的标注规范 |
| 质量层 | 一批 5000 条，怎么保证错率在可接受范围 | 中到高 | 一致性、金标、抽检这套流程 |

国家的政策文件也是这个导向。《关于促进数据标注产业高质量发展的实施意见》（发改数据〔2024〕1822 号，2024 年 12 月印发）把数据标注产业定义为"对数据进行筛选、清洗、分类、注释、标记和质量检验等加工处理的新兴产业"。2026 年 6 月国家数据局印发的《关于推进行业高质量数据集建设的实施方案》（国数科基〔2026〕25 号）进一步要求引导标注从"以人为主"转向"人机协同、专家深度参与"，推广"模型预标注 + 人工校准""人工标注 + 模型检验"。对新手来说，这意味着纯点标签的活会越来越少，定规范、判边界、懂业务的人会更值钱。

条数也不是越多越好。论文《LIMA: Less Is More for Alignment》只用 1000 条精心筛选的提示和回复去微调一个 65B 参数的模型，就得到了相当强的对话和指令跟随能力。起作用的是数据的质量和多样性，不是数量。

> **新手常见疑问：标注是不是过两年就没价值了？**
> 会被模型预标注替代的是重复劳动，不是判断。一条数据该归哪类、规范该补哪条、模型这次为什么错，这些判断仍然要由人来做。入门阶段做标注，真正的收获是借标注把业务摸透。

### 1.3 iOS 开发者的迁移优势

你已经有三样东西可以直接用上。一是工程习惯：JSON、脚本、调试、版本管理，这些是清洗和质检脚本的日常。二是用户视角：你做过 App，知道真实用户的问法有多随意，写评测用例时不容易只写"标准问法"。三是业务知识：OBD 盒子、故障码展示、车辆信息这些你本来就在做，政策里说的"专家深度参与"的标注，你就是那个专家。

---

## 二、数据集长什么样：三种用途与标注类型

### 2.1 三种用途的数据集

同样是"带答案的数据"，按用途分三种，做法完全不同：

| 数据集 | 英文 | 用来干什么 | 本项目一期 | 谁来用 |
|---|---|---|---|---|
| 训练集 | Training Set / SFT Data（SFT 即 Supervised Fine-Tuning，监督微调，用带标准答案的数据教模型怎么答） | 微调模型的参数 | 不做（见总览"刻意不涉及"） | 算法工程师 |
| 评测集 | Evaluation Set / Golden Set | 给 Agent 打分，改版后回归 | 重点 | Agent 开发者 |
| 知识库 | Knowledge Base（供 RAG 检索） | 让模型回答有出处 | 重点 | 后端、Agent 开发者 |

本项目一期不做微调，所以你的产出主要流向评测集和知识库。训练集的概念了解即可，协作沟通时会用到。

### 2.2 一条数据长什么样

数据通常存成 JSONL（JSON Lines，一行一条 JSON）或者 CSV。一行一条，方便脚本逐行处理，也方便标注工具导入导出。一条车务问法的标注数据可以是：

```json
{"id": "q-0001", "question": "仪表盘上有个发动机形状的灯亮了", "intent": "查故障", "annotator": "zhang", "golden": false}
{"id": "q-0002", "question": "P0420 是什么意思，严重吗", "intent": "解读故障", "annotator": "li", "golden": true}
```

`id` 是稳定编号，后面所有脚本、报告都靠它指代这条数据；`golden` 标记它是不是金标（见第五章）；`annotator` 记录谁标的，出了分歧能回头找人对齐。

### 2.3 标注类型家族

| 标注类型 | 英文 | 做什么 | 车务例子 |
|---|---|---|---|
| 文本分类 | Text Classification（意图分类 Intent Classification） | 整句话归到一个标签 | "帮我找个氧传感器" → 找配件 |
| 实体标注 | Named Entity Recognition（NER） | 在句子里框出关键片段并定类型 | "我的 P0420 什么意思" 里框出 P0420，类型是故障码 |
| 问答对 | QA Pair / Instruction-Response | 写出标准回答 | 故障码 P0420 的原因、风险和处理建议 |
| 偏好排序 | Preference Labeling | 两个回答里挑更好的 | 两版维修建议哪个更准确 |
| 工具调用标注 | Tool Call Labeling | 标"应该调哪个工具、参数是什么" | 应调 OBD 故障记录接口，参数是车辆 VIN |
| 回复评审 | Response Rating | 给模型的回复打分 | 准确性 1~5 分、有没有幻觉 |

初级工作从文本分类和问答对入手最稳，边界清楚、容易验证。工具调用标注和回复评审需要先懂 Agent 的运行方式，读完 Agent 篇第三、十章再做。

---

## 三、数据清洗

### 3.1 清洗到底清什么

拿到一批原始数据，按下面的顺序过一遍：先去掉明显无效的，再去重，最后脱敏，这样脱敏要处理的行数最少。

| 步骤 | 清什么 | 为什么 |
|---|---|---|
| 去空 | 关键字段为空的行 | 没有问题文本的行没法标 |
| 去乱码 | 编码错乱、全是符号、全是表情的行 | 模型学不到东西，还干扰统计 |
| 去低质 | 广告、灌水、单字回复 | 拉低数据集整体质量 |
| 规整 | 去首尾空白、统一大小写、统一全半角 | 否则"P0420"和"p0420 "被当成两条 |
| 去重 | 完全重复、近似重复 | 重复数据让评测结果虚高 |
| 脱敏 | 手机号、车牌、车架号、姓名 | 合规要求，也防止个人数据进代码仓库 |

### 3.2 用 pandas 跑一遍基础清洗

pandas 是 Python 里处理表格数据的库，相当于"代码版 Excel"。下面的脚本覆盖去空、规整、精确去重三步：

```python
import pandas as pd

df = pd.read_csv("raw_questions.csv", encoding="utf-8")   # 读入；中文导出件常是 gbk
before = len(df)
df = df.dropna(subset=["question"])           # 问题为空的行丢掉
df["question"] = df["question"].str.strip()   # 去首尾空白
df = df.drop_duplicates(subset=["question"])  # 问题完全相同的只留一条
print(before, "->", len(df))                  # 清洗前后行数，写进汇报
df.to_csv("clean_questions.csv", index=False, encoding="utf-8")
```

每一批都打印并记录"清洗前多少、清洗后多少、删掉的原因分布"。后面有人质疑数据为什么少了，这是唯一的凭据。

### 3.3 近似重复：说法差一点的怎么判

精确去重只认字面完全相同。"发动机灯亮了"和"发动机的灯亮了"字面不同，意思一样，评测集里放两条等于同一道题考两次。近似重复检测（Near-duplicate Detection）常用 MinHash（最小哈希）：给每条文本算一个"指纹"，指纹足够像就判为重复。再配合 LSH（Locality-Sensitive Hashing，局部敏感哈希，把相似的指纹分到同一个桶里），就不用每两条都比一遍。

```python
from datasketch import MinHash, MinHashLSH

lsh = MinHashLSH(threshold=0.8, num_perm=64)   # 相似度 0.8 以上算近似重复
def sig(text):                                 # 把一句话变成指纹
    m = MinHash(num_perm=64)
    for ch in text:                            # 短句按单字切就够；长文档建议按 2 字一组切
        m.update(ch.encode("utf-8"))
    return m

dups = []
for i, q in enumerate(df["question"]):
    m = sig(q)
    if lsh.query(m):                           # 已有相似指纹，记为重复
        dups.append(i)
    else:
        lsh.insert(str(i), m)                  # key 必须是字符串
print(len(dups), "条近似重复")
```

阈值不是固定的：意图分类数据可以调高一点（0.9），因为"查故障"和"解读故障"两条问法本来就很像，不能误删；垃圾内容过滤可以调低（0.6~0.7）。判出来的重复先导出来人工看一眼，确认没问题再删。

### 3.4 脱敏：哪些字段必须处理

个人身份信息（Personally Identifiable Information，PII）指能定位到具体个人的信息。车务数据里常见的是手机号、车牌号、姓名、地址，以及车架号（VIN，Vehicle Identification Number）。VIN 能关联到具体车主和车辆，按个人信息对待。

```python
import re
PHONE = re.compile(r"1[3-9]\d{9}")             # 11 位手机号
df["question"] = df["question"].str.replace(PHONE, "<手机号>", regex=True)
```

两个原则。第一，保留格式：VIN 在本项目里是工具调用的必填参数，直接删掉会让数据失去用途，应该替换成一个格式合法的假 VIN（17 位，不含 I、O、Q）。第二，原始数据不出本地：脱敏前的原文不要提交进 git，也不要贴到群里。

---

## 四、数据标注

### 4.1 标注规范

标注规范（Annotation Guideline）是一份"什么情况算哪个标签"的说明。它是标注工作里最重要的产物，比标的那些数据更重要：数据标错了可以重标，规范错了整批都得重来。

一份能用的规范要有五块内容：

1. 标签定义：每个标签一句话定义，外加"不属于"的边界。
2. 正例与反例：每个标签至少三条正例，以及容易混淆的反例。
3. 边界案例：两条规则打架时听谁的。
4. 多标签规则：一句话同时属于两个标签时，取哪个。
5. 不确定怎么办：标"待定"并记录，而不是凭感觉硬标。

车务助手意图分类的规范示例（v0 草稿，正式版需团队评审）：

| 标签 | 定义 | 正例 | 反例（不属于） |
|---|---|---|---|
| 查故障 | 想知道车当前有没有故障、有什么故障码 | "我的车最近有什么问题" | "P0420 什么意思"（这是解读） |
| 解读故障 | 已知故障码或症状，想了解原因、风险、处理 | "P0420 严重吗" | "帮我看看有没有故障"（这是查） |
| 找配件 | 想找适配的配件或商品 | "有没有合适的氧传感器" | "氧传感器是干嘛的"（这是解读） |
| 下单 | 明确表达购买意图 | "帮我下了刚才那个" | "这个多少钱"（这是找配件） |
| 保养 | 保养、年检、油耗、驾驶习惯类 | "多少公里换机油" | — |
| 闲聊 | 与车无关的问候、闲谈 | "你好" | — |
| 其他 | 与车有关但不在以上类别 | "怎么绑定新的 OBD 盒子" | — |

边界规则示例：用户先问故障再问配件，按最后一句的主要意图标；一句话里同时问故障和价格的，标最后那个动作对应的标签。规则怎么定都可以，但必须定下来并写进规范，否则两个标注员的一致性永远上不去。

### 4.2 标注工具：Label Studio 与 doccano

小批量（几十到几百条）用 Excel 加下拉框就够。量大了上专门的标注工具，它们提供导入导出、多人协作、统计进度这些功能。

| 工具 | 定位 | 适合 | 入口 |
|---|---|---|---|
| Label Studio | 开源数据标注平台，支持文本、图像、音频、视频 | 任务类型多、后续可能标图片 | `http://localhost:8080` |
| doccano | 开源文本标注工具，轻量 | 只标文本：分类、实体、问答 | `http://localhost:8000/auth` |

两个工具都要求 Python 3.8 以上。都是开源的，pip 安装的版本本地使用不收费；Label Studio 企业版的功能和价格以官网为准。

**macOS** 上用 pip 安装 Label Studio（在"终端"里执行，装过 Xcode 的机器一般不会报错）：

```bash
python3 -m venv env && source env/bin/activate   # 建并激活虚拟环境
python -m pip install label-studio                # 安装
label-studio start                                # 启动后浏览器自动打开 8080 端口
label-studio start --port 9001                    # 8080 被占用时换端口
```

也可以用 Homebrew（macOS 的包管理器，没装的话去 brew.sh 按首页那一条命令装）：

```bash
brew tap humansignal/tap
brew install humansignal/tap/label-studio
label-studio                                      # 启动
```

**Windows** 原生环境用 pip 装 Label Studio 时，容易在编译 lxml 这个依赖包时失败，官方给的替代路径是 Docker，在 PowerShell 里：

```powershell
docker run -it -p 8080:8080 -v ${PWD}/mydata:/label-studio/data heartexlabs/label-studio:latest
```

或者在 WSL 里按上面 macOS 的 bash 命令安装。

doccano 轻很多，Windows 和 macOS 都能直接 pip 装。启动后在浏览器里的操作路径是：

1. `http://localhost:8000/auth` 登录，默认账号 admin / password，登录后立即改密码；
2. `Projects → Create` 新建项目，选项目类型（如 Text Classification）；
3. `Dataset → Actions → Import Dataset` 导入数据，文本文件用 CSV 或 JSON 格式；
4. 点 `Annotate` 开始标；
5. 标完 `Dataset → Actions → Export dataset` 导出。

### 4.3 预标注：模型打草稿，人来校准

人工从零标 1000 条很慢。现在的通行做法是让大语言模型（LLM，Large Language Model）先标一遍（预标注，Pre-labeling），人只检查和改错。前提是规范必须先写好，因为提示词里的标签定义就是从规范里来的。

用 DeepSeek 做意图预标注的最小脚本（接入方式同 Agent 篇第四章，API Key 的获取见该篇 SOP 第 0 步）：

```python
import json
from openai import OpenAI

client = OpenAI(api_key="你的key", base_url="https://api.deepseek.com")
LABELS = "查故障 / 解读故障 / 找配件 / 下单 / 保养 / 闲聊 / 其他"
SYSTEM = f"""你是车务助手的标注员。把用户问题归入一个意图，只输出 json，
格式：{{"intent": "标签", "reason": "一句话理由"}}。可选标签：{LABELS}。"""

def pre_label(text):
    resp = client.chat.completions.create(
        model="deepseek-flash",
        messages=[{"role": "system", "content": SYSTEM},
                  {"role": "user", "content": text}],
        response_format={"type": "json_object"},   # 强制输出合法 JSON
        max_tokens=200)                            # 防止 JSON 被截断
    raw = resp.choices[0].message.content
    if not raw or not raw.strip():                 # 非 JSON 内容会被替换成空格
        return None
    return json.loads(raw)["intent"]
```

让模型顺带输出一句"理由"，校对时能快速判断它有没有理解错，比只给一个标签好改得多。

---

## 五、质检：怎么知道标得对

### 5.1 一致性：先看两个人标得一样不一样

标注最大的风险不是慢，是标错了没人知道。最直接的检测方法是让两个人独立标同一批数据，看结果是否一致，这就是标注者间一致性（Inter-Annotator Agreement，IAA）。

光看"一致率"会骗人。假设 95% 的问题都是"查故障"，两个人闭着眼全标"查故障"，一致率也有 95%。Kappa 系数（Cohen's Kappa）就是为了扣掉这部分"碰巧一致"：它把观察到的一致率减去随机情况下也能达到的一致率，再归一化。两人用 Cohen's Kappa，三人及以上用 Fleiss' Kappa。

| Kappa 范围 | 一致性水平 | 该做什么 |
|---|---|---|
| < 0.2 | 极弱 | 规范有根本性歧义，推倒重写定义 |
| 0.21 ~ 0.40 | 尚可 | 边界规则缺失，补边界案例 |
| 0.41 ~ 0.60 | 中等 | 可用，但继续补反例 |
| 0.61 ~ 0.80 | 较高 | 正常水平，可以放量 |
| 0.81 ~ 1.00 | 几乎完全一致 | 很好；若接近 1，检查是不是样本太简单 |

区间的解读方式沿用 Landis & Koch（1977）的通用划分，但多少算达标由团队自己定。一个合理的起步做法是试标阶段达到 0.6 以上再放量，低于 0.4 先改规范再标。

```python
from sklearn.metrics import cohen_kappa_score
a = ["查故障", "解读故障", "闲聊", "找配件", "其他"]   # 甲标的
b = ["查故障", "解读故障", "找配件", "找配件", "其他"]   # 乙标的，只有第 3 条不同
print(cohen_kappa_score(a, b))   # 两条列表必须等长、顺序对齐
```

这段的输出是 0.75。如果乙错了两条，掉到 0.5；错三条，只剩 0.25。样本这么少时分数波动很大，所以试标至少要 30 条以上才有参考价值。

### 5.2 金标与抽检：放量之后怎么监控

一致性只在试标阶段算。正式标注时靠两个手段持续监控：

- 金标（Golden Set）：把已知答案的样本混进任务里，不告诉标注员。每个标注员的金标准确率就是他的实时质量分，连续不达标的暂停并回炉看规范。
- 抽检（Spot Check）：质检人员从每批已标数据里随机抽一部分重新标。起步可以按 10% 抽，金标按 5% 埋，之后根据错误率调整。

### 5.3 版本记录：出了问题能回溯

每批数据至少记四样东西：数据版本号、规范版本号、标注人、标注日期。规范改了之后，老数据要不要重标、重标哪一部分，都靠这份记录来判断。这和你熟悉的 git 提交记录是一回事，只是对象换成了数据集。

---

## 六、评测集与坏例分析

### 6.1 评测集：把"标答案"变成"标期望行为"

Agent 的评测集不写标准回答，写期望行为。Agent 篇 10.2 要求回归用例集包含 20~50 条真实问法，每条写清三件事：应调用哪些工具、回答里应包含哪些事实、禁止哪些行为。这本质上就是工具调用标注加回复评审的组合。

写用例时最容易犯的错是只写"标准问法"。真实用户会说"那灯一直闪咋办"，不会说"请查询我的故障码"。你做过 App 端，这部分最能发挥：把历史客服里出现过的口语问法都收进来。

### 6.2 坏例归因：答错的题怎么分

线上答错的对话（坏例，Bad Case）收回来之后，先归因再处理。归因分四类，每类对应不同的处理动作：

| 归因 | 现象 | 回流到哪里 |
|---|---|---|
| 知识缺失 | 知识库里根本没有这条信息 | 补知识库（第七章） |
| 意图理解错 | 该调工具没调，或调错了 | 加评测用例，改工具描述（Agent 篇第三章） |
| 工具数据有问题 | 调对了工具，返回的数据是脏的 | 回清洗（第三章） |
| prompt 问题 | 资料都在，模型还是答错 | 改 prompt，并过一遍回归（Agent 篇 8.4、10.2） |

分错类别的代价很高：知识缺失被当成 prompt 问题去改 prompt，改多少次都没用。拿不准的时候，把这条样本手动走一遍"该调什么工具、该查到什么"，归因就有了依据。

### 6.3 LLM-as-judge 的人工校准

让模型当裁判（LLM-as-judge）给回复打分，速度快但有偏差。做法是：模型打完分，人工抽 10%~20% 复核，看人机分歧集中在哪类样本上。分歧大的那几类，要么把评分标准写细，要么改回人工标。

---

## 七、知识库整理

检索增强生成（RAG，Retrieval-Augmented Generation）的思路是"先查资料再回答"：把文档拆成小块存起来，用户提问时搜出相关的小块喂给模型。后端篇五讲的是检索通道怎么搭，这一章讲资料本身怎么整理，这是数据侧的活。

| 步骤 | 做什么 | 易错点 |
|---|---|---|
| 文档清洗 | 去掉网页标签、页眉页脚；故障码统一成大写；表格转成一句一句的文本 | 表格直接丢进去，检索出来是断行碎片 |
| 切块（Chunking） | 一个故障码一块，或一个主题一块；相邻块留少量重叠（Overlap） | 块太大检索不准，太小丢失上下文 |
| 补元数据（Metadata） | 每块打上故障码、车系、严重程度等字段 | 没有元数据就没法按车系过滤 |
| 写问答对 | 为高频问题写"问题—答案"对，答案引用自原始资料 | 答案里混进了资料没有的"经验之谈" |

整理完的验收方式是坏例集评测（总览 M4 的"知识库 embedding 质量优化"）：准备一批应该能查到的问题，逐条检查能不能检索到正确的那一块。检索不到的，回头调块大小，或者在块里补上用户实际的问法。

---

## 八、实操全流程（SOP）：从一堆原始数据到可用数据集

> 本节是"执行线"，前面各章是"知识点"。目标是产出一批通过质检、带版本号的意图标注数据，并交到评测集或知识库手里。命令分 Windows（PowerShell）和 macOS（终端）两套。

### 8.0 全景步骤总览（收藏这张）

```
第 0 步 [环境与数据准备] → 第 1 步 [数据摸底] → 第 2 步 [清洗] → 第 3 步 [写规范 v0.1]
→ 第 4 步 [两人试标 30~50 条，算 Kappa] → 第 5 步 [改规范，达标后放量标注]
→ 第 6 步 [质检：抽检 + 金标] → 第 7 步 [导出 JSONL，记版本] → 第 8 步 [交付到评测集 / 知识库]
→ 第 9 步 [线上坏例回流，进入下一轮]
```

### 8.1 第 0 步：环境与数据准备

| 要准备什么 | 怎么拿到 | 费用 |
|---|---|---|
| Python 3.8 以上 + 虚拟环境 | 官网安装包；venv 是 Python 自带的 | 免费 |
| 清洗与质检依赖 | `pandas`、`scikit-learn`、`datasketch`、`openai` | 免费 |
| 标注工具 | Label Studio 或 doccano（4.2 节） | 开源版免费 |
| DeepSeek API Key | 只做人工标注不需要；做预标注才要，申请入口见 Agent 篇 | 按用量计费，价格见官方页 |
| 原始数据 | 向团队要一份用户问法或客服记录 | — |
| 第二位标注员 | 试标和一致性计算需要两个人 | — |

macOS 在"终端"里建虚拟环境并装依赖：

```bash
python3 -m venv env                  # 新版 macOS 没有 python 命令，要写 python3
source env/bin/activate              # 激活，命令行前面会出现 (env)
pip install pandas scikit-learn datasketch openai
```

Windows 在 PowerShell 里：

```powershell
python -m venv env                    # 在项目目录下建虚拟环境
.\env\Scripts\Activate.ps1           # 激活
pip install pandas scikit-learn datasketch openai
```

装完之后 `python --version` 能打印版本号、`pip list` 能看到 pandas，环境就绪。两套系统后面的命令完全一样。

### 8.2 第 1 步：数据摸底

在项目目录下用 Python 打开原始数据，回答四个问题：多少行、有哪些字段、关键字段缺失多少、重复多少。用 3.2 节脚本里的 `len(df)` 和 `drop_duplicates` 前后的差值就能得到。完成后拿到一张数据画像，以及一份清洗计划。

### 8.3 第 2 步：清洗

按 3.1 节的顺序跑一遍，脱敏放在最后。完成后拿到 `clean_*.csv` 和一份清洗记录（前后行数、删除原因分布、脱敏规则）。

### 8.4 第 3 步：写规范 v0.1

在一份团队都能编辑的共享文档里（飞书文档、Markdown 都行），按 4.1 节的五块内容起草，标签定义和边界规则必须写全，文档开头标版本号 `v0.1`。完成后拿到一份团队评审过的规范文档。

### 8.5 第 4 步：试标并算一致性

从清洗后的数据里分层抽样 30~50 条（每个标签都要有样本，否则 Kappa 算不出来）。把样本导入 doccano，给两位标注员各建一个账号，两人独立标完；样本少的话一人发一份 Excel 分别标也可以。然后用 5.1 节脚本算 Kappa。完成后拿到一个分数和一份分歧清单，每一条分歧都是规范没写清楚的地方。

### 8.6 第 5 步：改规范，放量标注

逐条看分歧清单，把新的边界规则补进规范，升版本号。Kappa 达到团队阈值后开始正式标注；量大的时候用 4.3 节的预标注脚本先生成，再在标注工具里校对。

### 8.7 第 6 步：质检

按 5.2 节抽检并埋金标。发现的问题分两类：个别人的错误，回炉；系统性错误（同一类问题很多人都错），改规范并重标受影响的部分。

### 8.8 第 7 步：导出与版本记录

从工具导出 JSONL 或 CSV，按 5.3 节记下版本信息。完成后拿到一个可被脚本直接读取的数据集文件。

### 8.9 第 8 步：交付到评测集或知识库

意图标注数据可以转成评测用例（6.1 节）；知识文档按第七章整理后交给后端进知识库。交付时附上规范和数据画像，让使用方知道这份数据能用来做什么、不能做什么。

### 8.10 第 9 步：坏例回流

上线后按 6.2 节归因线上坏例，该补数据的回到第 1 步。这是一个持续循环，不是一次性项目。

---

## 九、常见报错与排查

> 共同规律：环境问题按系统分，macOS 集中在命令名和权限保护上，Windows 集中在脚本执行策略和依赖编译上；清洗脚本的问题出在编码上；预标注脚本的问题出在 JSON 输出上。

### 9.1 macOS 提示找不到 python 命令

终端里执行 `python` 报出：

```
zsh: command not found: python
```

原理（新手版）：新版 macOS 的终端里只有 `python3` 这个命令，没有 `python`。

**怎么办**：所有命令把 `python` 换成 `python3`，比如 `python3 -m venv env`、`python3 clean.py`。虚拟环境激活之后，里面的 `python` 就可以用了。

**预防**：写脚本说明时按系统分开写，别把 Windows 的命令直接贴给 Mac 同事。

### 9.2 Windows 激活虚拟环境提示"禁止运行脚本"

PowerShell 里执行激活脚本报出：

```
.\env\Scripts\Activate.ps1 : 无法加载文件 ...\Activate.ps1，因为在此系统上禁止运行脚本。
```

原理（新手版）：Windows 默认不允许运行任何 PowerShell 脚本，激活脚本也在其中。

**怎么办**：在 PowerShell 里执行一次 `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`，之后重新激活。这个设置只影响当前用户，且允许本地脚本运行、远程脚本需签名。

**预防**：无，每台新电脑都要设一次。

### 9.3 macOS 执行 pip install 报 externally-managed-environment

没激活虚拟环境就直接装包，报出：

```
error: externally-managed-environment
```

原理（新手版）：用 Homebrew 装的 Python 把自己标记成"由外部管理"，不允许往系统环境里直接 pip install，防止把系统工具依赖的包弄坏。

**怎么办**：先按 8.1 节建并激活虚拟环境，再执行 pip install。看命令行前面有没有 `(env)`，有才说明在虚拟环境里。

**预防**：装任何包之前都先确认虚拟环境已激活。

### 9.4 macOS 安装依赖时报 xcrun 错误

pip 装到一半报出：

```
xcrun: error: invalid active developer path (/Library/Developer/CommandLineTools)
```

原理（新手版）：有些包带 C 代码，安装时要现场编译，编译器来自 Xcode 的命令行工具（Command Line Tools），没装就找不到。

**怎么办**：终端里执行 `xcode-select --install`，在弹出的窗口里点"安装"，等它装完再重新 pip install。

**预防**：装过完整 Xcode 的机器一般不会遇到，比如你日常打包 iOS 应用的这台。

### 9.5 Windows 上 pip 装 Label Studio 失败

安装过程中卡在 `Building wheel for lxml` 并报错。

原理（新手版）：lxml 是一个带 C 扩展的包，Windows 上默认安装方式可能缺少编译环境。

**怎么办**：
1. 改用 Docker（4.2 节的 PowerShell 命令），这是官方给 Windows 的路径；
2. 或者在 WSL 里按 4.2 节的 bash 命令安装；
3. 实在要原生安装，按官方安装排障页手动装 lxml 的预编译包。

**预防**：Windows 上直接走 Docker 或 WSL，不要在原生 PowerShell 里硬装。

### 9.6 启动 Label Studio 报端口被占用

浏览器打不开页面，终端提示 8080 端口已被占用。两个系统都会遇到。

原理（新手版）：同一台电脑上同一个端口只能给一个程序用，8080 是很多开发工具的默认端口。

**怎么办**：换成 `label-studio start --port 9001`，浏览器访问 `http://localhost:9001`。

**预防**：固定用一个不常见的端口。

### 9.7 读 CSV 报 UnicodeDecodeError

pandas 读文件时报出：

```
UnicodeDecodeError: 'utf-8' codec can't decode byte 0xb7 in position 12: invalid start byte
```

原理（新手版）：文件是用另一种编码保存的，Python 按你指定的编码去读，读到对不上的字节就报错。Windows 上导出的中文 CSV 常是 gbk 编码，macOS 上的多是 UTF-8。

**怎么办**：
1. 把 `encoding="utf-8"` 改成 `"gbk"` 或 `"gb18030"`（后者覆盖更全）再试；
2. 两种都报错，说明文件里混了多种编码，加参数 `encoding_errors="replace"`，坏字节会变成替换符，之后再把这些行筛掉。

**预防**：所有脚本导出时统一写 `encoding="utf-8"`，团队约定只用这一种编码。

### 9.8 Excel 导出的 CSV 第一列用不了

`df["id"]` 报出 `KeyError: 'id'`，但 `print(df.columns.tolist())` 里明明有一列叫 `id`。两个系统的 Excel 都会碰到。

原理（新手版）：Excel 另存为"CSV UTF-8"时，会在文件开头写入 BOM（Byte Order Mark，字节顺序标记，3 个看不见的字节）。用 `utf-8` 读的时候，这 3 个字节粘在第一列的列名前面，所以列名其实不是 `id`。

**怎么办**：把 `encoding="utf-8"` 换成 `encoding="utf-8-sig"`，它读文件时会自动跳过 BOM；没有 BOM 的 UTF-8 文件也能正常读。

**预防**：读 UTF-8 的 CSV 一律用 `utf-8-sig`。

### 9.9 Kappa 分数很低甚至为负

两人试标后 `cohen_kappa_score` 的输出低于 0.4。

原理（新手版）：分数低说明规范有歧义，两个人在边界情形上各自理解不同。

**怎么办**：
1. 把两人不一致的样本全部列出来，逐条讨论"你为什么标这个"；
2. 每一条分歧都在规范里补一条边界规则，升版本号；
3. 用新一批样本重新试标，不要拿旧样本重算。

**预防**：规范里每个标签都写反例，不只是写定义。

### 9.10 Kappa 算出来是 nan，并提示 UndefinedMetricWarning

原理（新手版）：当某个标注员用到的标签只有一个，或两人共用的标签只有一个时，Kappa 在数学上没有定义，scikit-learn 会返回 nan。

**怎么办**：试标样本按标签分层抽样，保证每个标签至少有几条样本，且两人都见过所有标签。

**预防**：抽样脚本先按标签分组再抽，不要直接随机抽。

### 9.11 预标注返回空内容或请求卡住

`resp.choices[0].message.content` 是一串空格，或者请求长时间不返回。

原理（新手版）：DeepSeek 的 JSON Output 有两个硬性要求：提示词里必须出现 `json` 字样，并给出 JSON 格式样例；不满足时模型可能一直输出空白直到达到 token 上限。另外，模型输出如果无法被识别为 JSON，接口会把非 JSON 内容替换成空格，所以 content 看起来是空的。

**怎么办**：
1. 检查 system 提示词里有没有 `json` 这个词和格式样例；
2. 代码里对空 content 做兜底，重试一次；
3. 仍然为空的样本记下来，留给人工标。

**预防**：用 4.3 节脚本的 SYSTEM 写法，别自己精简。

### 9.12 json.loads 报 JSONDecodeError

原理（新手版）：JSON 被截断了，多半是 `max_tokens` 太小。

**怎么办**：把 `max_tokens` 调大（比如 500），并检查 `resp.choices[0].finish_reason` 是不是 `"length"`。

**预防**：让模型只输出必要字段，理由控制在一句话以内。

---

## 十、高频速查表

**每批数据交付前的检查清单**（收藏）：

```
□ 清洗记录：前后行数、删除原因分布
□ 脱敏：手机号 / 车牌 / VIN / 姓名已处理，原文未进 git
□ 规范：有版本号，每个标签有定义、正例、反例、边界规则
□ 一致性：试标 Kappa 达到团队阈值
□ 质检：抽检已做，金标已埋，错误已分类
□ 版本记录：数据版本、规范版本、标注人、日期
□ 使用说明：这份数据能做什么、不能做什么
```

**Windows 与 macOS 命令对照**：

| 要做的事 | macOS（终端） | Windows（PowerShell） |
|---|---|---|
| 建 Python 命令 | `python3` | `python` |
| 建虚拟环境 | `python3 -m venv env` | `python -m venv env` |
| 激活 | `source env/bin/activate` | `.\env\Scripts\Activate.ps1` |
| 装 Label Studio | pip 或 Homebrew（4.2 节） | Docker 或 WSL（4.2 节） |
| 装包前先检查 | 命令行前有 `(env)` | 命令行前有 `(env)` |

**标注类型选型**：

| 需求 | 选哪种标注 | 工具建议 |
|---|---|---|
| 给问法分类 | 文本分类 | 几十条用 Excel；上百条用 doccano |
| 框出故障码、车型等片段 | 实体标注 | doccano 或 Label Studio |
| 写标准回答 | 问答对 | 共享文档或表格，人工为主 |
| 标"该调哪个工具" | 工具调用标注 | 表格 + Agent 篇第三章的用例格式 |
| 给模型回复打分 | 回复评审 | Label Studio 或 LLM-as-judge + 人工抽检 |

**归因速查**（线上坏例先走这张）：

```
① 知识库里有没有这条信息？没有 → 知识缺失，补知识库
② 该调的工具调了吗？没调 → 意图理解错，加用例、改工具描述
③ 工具返回的数据对吗？不对 → 数据脏，回清洗
④ 以上都对还答错 → prompt 问题，改完过回归
```

---

## 十一、学习路线：这个体系要懂哪些知识

分三层，按顺序来，不必一次学完。

| 层次 | 要懂什么 | 学到什么程度 | 对应本文档 |
|---|---|---|---|
| 第一层：必修 | Python 基础（列表、字典、读写文件、函数）；JSON 与 JSONL；正则表达式 | 能看懂并修改第三、四章的脚本 | 二、三、四 |
| | pandas 读写、去空、去重 | 能独立完成一次清洗 | 三 |
| | 标签体系与标注规范写法 | 能起草一份规范 | 四 |
| | 一致性与 Kappa | 能算、能解释分数 | 五 |
| 第二层：够用 | 调大模型 API（DeepSeek JSON Output） | 能跑通预标注 | 四 |
| | 评测集、回归用例、期望行为的写法 | 能写 20 条用例 | 六 |
| | RAG 与切块的概念 | 能整理一份知识文档 | 七 |
| | 坏例归因 | 能把一条坏例分到四类里 | 六 |
| 第三层：进阶 | 微调（SFT）与 LoRA（Low-Rank Adaptation，低秩适配，只训练一小部分参数的省钱微调法）；Embedding（嵌入，把文字变成一串数字，意思相近的数字也相近）与向量检索；LLM-as-judge 的偏差处理；多模态标注 | 知道是什么、什么时候需要 | — |

第三层里，微调在本项目一期不做（总览明确"刻意不涉及"），了解概念即可；Embedding 与向量检索在后端篇五和 Agent 篇五有讲；工具调用的细节在 Agent 篇第三章。你的 iOS 背景在第三层没有直接对应的经验，但前两层需要的工程习惯你已经有了。

---

## 附录：实操入口地图

| 要做的事 | 位置（界面 / 命令） | 操作说明 |
|---|---|---|
| macOS 建虚拟环境并装依赖 | 终端：`python3 -m venv env` → `source env/bin/activate` → `pip install ...` | 报错见 9.1、9.3、9.4 |
| Windows 建虚拟环境并装依赖 | PowerShell：`python -m venv env` → `.\env\Scripts\Activate.ps1` → `pip install ...` | 报错见 9.2 |
| 跑清洗脚本 | 项目目录下 `python clean.py` | 读文件报错见 9.7、9.8 |
| macOS 启动 Label Studio | 终端：`label-studio start`（安装见 4.2 节） | 浏览器开 `http://localhost:8080`，首次需注册账号 |
| Windows 启动 Label Studio | PowerShell 执行 4.2 节的 `docker run ...` | 同上；端口冲突见 9.6 |
| 启动 doccano | 终端：`pip install doccano` → `doccano init` → `doccano createuser` → `doccano webserver`，另开一个终端窗口 `doccano task` | 浏览器开 `http://localhost:8000/auth`，默认账号 admin / password，登录后立即改密码 |
| 在 doccano 里导数据 | `Dataset → Actions → Import Dataset` | 文本文件用 CSV 或 JSON 格式 |
| 在 doccano 里标注 | 项目页点 `Annotate` | 逐条点标签 |
| 从 doccano 导出 | `Dataset → Actions → Export dataset` | 导出后按 5.3 节记版本 |
| 写标注规范 | 团队共享文档（飞书文档、Markdown） | 按 4.1 节五块内容写，开头标版本号 |
| 算一致性 | Python：`cohen_kappa_score(a, b)` | 两条列表等长、顺序对齐 |
| 跑预标注 | 项目目录下 `python prelabel.py` | 空返回见 9.11 |
| 申请 DeepSeek API Key | `https://platform.deepseek.com/api_keys` | 详细步骤见 Agent 篇 SOP 第 0 步 |

**排障"动手顺序"速查**（收藏）：

```
① 环境类报错：先看是哪个系统（macOS 9.1、9.3、9.4；Windows 9.2、9.5）
② 脚本报错：看报错第一行是编码（9.7、9.8）还是 JSON（9.11、9.12）
③ 分数不对劲：先看样本量够不够 30 条、每个标签有没有样本（9.9、9.10）
④ 数据"少了"：翻清洗记录，确认每一行删除都有原因（3.2）
```

---

## 官方与参考链接

- Label Studio 安装指南（pip、Homebrew、Docker，以官方为准）：https://labelstud.io/guide/install
- Label Studio 启动参数（端口、数据目录）：https://labelstud.io/guide/start
- Label Studio 安装排障（Windows lxml 问题）：https://labelstud.io/guide/install_troubleshoot
- doccano 官方文档（安装、Quickstart、界面路径）：https://doccano.github.io/doccano/
- Homebrew 官网（macOS 包管理器安装）：https://brew.sh
- Apple Developer Forums：xcrun invalid active developer path 的处理：https://developers.apple.com/forums/thread/673827
- Python 官方论坛：macOS 上 externally-managed-environment 的说明：https://discuss.python.org/t/on-macos-14-pip-install-throws-error-externally-managed-environment/50352
- datasketch（MinHash 近似去重）：https://github.com/ekzhu/datasketch
- scikit-learn cohen_kappa_score（Kappa 定义与参数）：https://scikit-learn.org/stable/modules/generated/sklearn.metrics.cohen_kappa_score.html
- Python codecs 文档（utf-8-sig 说明）：https://docs.python.org/3/library/codecs.html
- DeepSeek JSON Output（response_format 规则、空内容说明）：https://api-docs.deepseek.com/zh-cn/guides/json_mode/
- DeepSeek 模型与价格（动态信息，以官方页面为准）：https://api-docs.deepseek.com/quick_start/pricing/
- 国家发展改革委等部门《关于促进数据标注产业高质量发展的实施意见》（发改数据〔2024〕1822 号）：https://www.gov.cn/zhengce/zhengceku/202501/content_6998194.htm
- 国家数据局《关于推进行业高质量数据集建设的实施方案》（国数科基〔2026〕25 号）：https://www.nda.gov.cn/sjj/zwgk/tzgg/0608/20260608172117399715004_mobile.html
- LIMA: Less Is More for Alignment（arXiv:2305.11206）：https://arxiv.org/abs/2305.11206
