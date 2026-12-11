# AdS/CFT 全息对偶与规范—引力对偶

> - **日期：** 2026-12-11 18:20（Asia/Shanghai）
> - **学科：** 物理学（诺贝尔物理学奖轨道）
> - **状态：** Open conjecture — 仅给出形式化陈述，尚未证明（NOT proved）。

> **诚实边界：**「有望获奖」仅为基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。云端无 Lean 工具链与 Mathlib 缓存；`Topic.lean` 中的 `sorry` 是开放目标，不代表已完成证明。

## 1. 研究背景

**AdS/CFT 对偶**（全息对偶，规范—引力对偶）主张：定义在反德西特（AdS）体时空中的量子引力/弦论，与定义在该体时空低一维边界上的共形场论（CFT）在数学上等价。该猜想由 **Juan Maldacena** 于 1997 年末（1998 年发表）在《The Large N Limit of Superconformal Field Theories and Supergravity》（Adv. Theor. Math. Phys. 2:231–252；arXiv:hep-th/9711200）中提出，随后由 Gubser–Klebanov–Polyakov（Phys. Lett. B 428:105，1998；arXiv:hep-th/9802109）与 Witten（《Anti De Sitter Space And Holography》，Adv. Theor. Math. Phys. 2:253，1998；arXiv:hep-th/9802150）给出精确的对应字典。标准范例把四维 N=4 超对称 Yang–Mills（边界 CFT）与 AdS₅ × S⁵ 上的 IIB 型超引力/弦论配对。

这一思想源自 Gerard 't Hooft 提出的**全息原理**（1993，arXiv:gr-qc/9310026），并由 Leonard Susskind 表述为量子原理（《The World as a Hologram》，J. Math. Phys. 36:6377，1995；arXiv:hep-th/9409089）：一个空间体积内的信息可编码在其边界上，熵界由面积而非体积设定（Bekenstein–Hawking 黑洞熵）。

**关键研究者：** Juan Maldacena（1968-09-10 生于布宜诺斯艾利斯；普林斯顿高等研究院 Carl P. Feinberg 教授）；协同发展者 S. Gubser、I. Klebanov、A. Polyakov、E. Witten、L. Susskind；综述见 Aharony–Gubser–Maldacena–Ooguri–Oz（Phys. Rept. 323:183–386，2000；arXiv:hep-th/9905111）。

**所获认可（非诺贝尔奖）：** Maldacena 获 2008 年 ICTP 狄拉克奖章（与 Polchinski、Vafa 共享）、2012 年 Milner/基础物理学突破奖、2012 年 Pomeranchuk 奖、2018 年洛伦兹奖章与阿尔伯特·爱因斯坦奖章，2013 年当选美国国家科学院院士。2023 年 ICTP 狄拉克奖章授予 Harvey、Klebanov、Shenker、Susskind，表彰其在对偶、黑洞与全息方面的贡献。迄今为止，AdS/CFT 本身**尚未**获得诺贝尔物理学奖。

## 2. 待解命题

- 对标准范例 N=4 SYM ↔ AdS₅ × S⁵，给出超越已检验的大 N/强耦合超引力区域的严格、非微扰等价证明。
- 为任意算符、有限 N 算符以及有限温度/黑洞背景建立精确完整的体—边界字典。
- 把全息原理从 AdS（负宇宙学常数）推广到现实的德西特宇宙学，并发展出能解决黑洞信息悖论的完整非微扰量子引力。
- 数学地位：一个被广泛检验但尚未证明的猜想；`Topic.lean` stub 以 `sorry` 记录该开放目标。

## 3. 预期贡献

- 通过定义更清晰的边界量子场论，给出量子引力的非微扰定义，推进量子引力理论的寻找。
- 提供计算桥梁：强耦合、难以解析的规范理论（如夸克—胶子等离子体、重离子碰撞）可借助对偶体中的弱耦合经典引力来研究（全息 QCD、全息超导体、非费米液体）。
- 为黑洞热力学与信息悖论提供概念性解决路径；时空与引力可能由边界纠缠涌现。

## 4. 局限与风险

- 纯理论方向，无直接实验室实验证实对偶，向德西特/现实宇宙学的推广仍属猜想。
- 证明只在大 N、强耦合极限下干净成立；有限 N 与修正项难以控制。
- 获奖风险：未经实验确认的理论框架仅偶尔被物理学委员会认可；'t Hooft 1999 年诺贝尔奖授予的是量子电动力学规范理论，并非 AdS/CFT。
- 本处 Lean stub 未在此编译，不主张任何形式化证明。

## 5. 应用场景

- 强耦合 QCD/夸克—胶子等离子体输运系数（剪切黏度）经对偶黑膜计算。
- 凝聚态全息模型：类高温超导非费米液体、全息超导体与奇异金属。
- 黑洞信息悖论、量子纠缠与时空涌现（"it from qubit"）。

## 6. 关键资料 References

1. J. Maldacena，《The Large N Limit of Superconformal Field Theories and Supergravity》，Adv. Theor. Math. Phys. 2:231–252（1998）；Int. J. Theor. Phys. 38:1113–1133（1999）；arXiv:hep-th/9711200。https://arxiv.org/abs/hep-th/9711200
2. S. Gubser、I. Klebanov、A. Polyakov，《Gauge Theory Correlators from Non-Critical String Theory》，Phys. Lett. B 428:105–114（1998）；arXiv:hep-th/9802109。https://arxiv.org/abs/hep-th/9802109
3. E. Witten，《Anti De Sitter Space And Holography》，Adv. Theor. Math. Phys. 2:253–291（1998）；arXiv:hep-th/9802150。https://arxiv.org/abs/hep-th/9802150
4. Aharony、Gubser、Maldacena、Ooguri、Oz，《Large N Field Theories, String Theory and Gravity》，Phys. Rept. 323:183–386（2000）；arXiv:hep-th/9905111。https://arxiv.org/abs/hep-th/9905111
5. G. 't Hooft，《Dimensional Reduction in Quantum Gravity》（1993）；arXiv:gr-qc/9310026。https://arxiv.org/abs/gr-qc/9310026
6. L. Susskind，《The World as a Hologram》，J. Math. Phys. 36:6377（1995）；arXiv:hep-th/9409089。https://arxiv.org/abs/hep-th/9409089
7. 普林斯顿高等研究院 Juan Maldacena 学者页（荣誉、简历）。https://www.ias.edu/scholars/maldacena
8. ICTP 狄拉克奖章——2008（Maldacena、Polchinski、Vafa）与 2023（Harvey、Klebanov、Shenker、Susskind）。https://www.ictp.it/prize/dirac-medal

## 7. 仓库结构

- `README.md` —— 中文摘要（本文件）。
- `README.en.md` —— 与中文章节逐条对齐的英文摘要。
- `Topic.lean` —— Lean 4 开放命题 stub（`namespace NobelDaily`；`sorry` 开放目标）。
- `lakefile.toml` —— Lake 配置；`lean_lib` 名 NobelDaily。
- `lean-toolchain` —— `leanprover/lean4:v4.37.0-rc1`。
- `.gitignore` —— 忽略 `/.lake`、`*.olean`、`*.ilean`、`lake-manifest.json`。
- `CHANGELOG.md` —— 0.1.0 初始条目（中英双语）。

## 8. 许可

Apache-2.0。本仓库为调研/形式化 stub，非原创科研成果，亦不做获奖预测。
