# Intel：从价值陷阱到技术反转

### 那个男人吹过的牛，居然实现了

<strong>写在前面</strong>

本文是前作《Intel：困境反转还是价值陷阱？一场低估值下注的逻辑与风险》的续篇，缘起于2025年10月9日Intel发布首款基于18A制程的 Client CPU “Panther Lake”和 Data Center CPU “Clearwater Forest”之后。

作为一名在 Intel 工作了十八年的老兵，我一直坚信，能领导这家科技巨头的公司的 CEO，必须是工程师出身的 CEO。当市场上充斥着各种以销售或者市场或者或财务思维主导的 CEO 时，一个真正懂技术、敢为工程下注的 CEO，显得多么可贵。

因此，本文带有强烈的感情色彩，它不是严谨的投资分析，不过，这是我最真诚的思考。

谨以此文献给所有曾在“摩尔定律的废墟上”坚持下来的工程师，也献给那个用信念扛起硅谷火种的男人。

## <strong>一、从 Panther Lake</strong><strong> 和 Clear</strong><strong>water</strong><strong> Forest</strong><strong> 说起</strong>

2025 年 10 月 9 日，Intel 正式宣布，基于18A制程的Client CPU “Panther Lake”和Data Center CPU “Clearwater Forest” 进入量产阶段。<br>对于大多数不了解半导体行业的人来说，这件事情听起来平平无奇，但在这个行内人眼中，它意味着一件足以载入史册的事：<strong>Intel </strong><strong>is back</strong><strong>！</strong>

![03.jpg](images/03.jpg)

## <strong>二、那个被嘲笑的誓言</strong>

时间回到三年前。 2021 年，Intel 股价跌破 30 美元，市场悲观情绪蔓延，几乎所有人都觉得这家公司已无翻身可能。<br>Pat Gelsinger 站在台上，画出那张路线图：<strong>“</strong><strong>2021-2022-2023-</strong><strong>2024”，</strong><strong>“Intel 7 → Intel 4 → Intel 3 → Intel 20A → Intel 18</strong><strong>A”“</strong><strong>四年五节点（5 Nodes in 4 Years）。”</strong>

几乎所有人都在心里默默吐槽：“看看你们以前，10nm难产，14nm +++++++的加号多的数不清，就这，你还想四年跨五代？”

![05.jpg](images/05.jpg)

<em>&#42;</em><em>Pat Gelsinger 在 2022 年的 Intel Accelerated 活动上发布 “Four Nodes in Five Years” 技术路线图。</em><br>

## <strong>三、三年后的现实：他真的做到了</strong>

三年多过去了，Intel竟然真的做到了。尽管在这之前，Pat 已被董事会提前解职，但他留下的路线图还在稳步推进。

Intel 18A 的正式宣布量产，这意味着 Intel 在节点推进上将开始赶上台积电，即使良率可能还没到完美水平，但能宣布量产，说明至少达到了可出货的区间。

当年被嘲笑的“吹牛”，如今已经能在硅片上跑出真产品。

诚然，若将Intel 18A与台积电的N2 (2nm) 以及N3 (3nm)相比，我们会发现，18A其实距离N2 （2nm）还有者不小的差距，但相比N3 (3nm)，已经不遑多让，况且，18A同时引入了背面供电 （powervia）和RobbonFET (GAA)这两大关键技术，而TSMC的背面供电延后至N2P实行。我们有理由相信，随着Intel 18A产线的持续优化，将来追平台积电 N2 (2nm) 的技术指标也不是不可能。

<strong>附：Intel 制程与</strong><strong>台积电</strong><strong>对比表</strong>

<table>
<tr><td>指标</td><td>Intel 18A</td><td>TSMC N2 (2nm)</td><td>TSMC N3 (3nm)</td></tr>
<tr><td>晶体管架构</td><td>RibbonFET (GAA) + PowerVia 背面供电</td><td>Nanosheet GAA（正面供电），BSPDN 延后至 N2P</td><td>FinFET + FinFlex</td></tr>
<tr><td>逻辑密度 (HD)</td><td>≈ 238 MTr/mm²</td><td>≈ 313 MTr/mm²</td><td>≈ 216–224 MTr/mm²</td></tr>
<tr><td>SRAM 密度</td><td>0.021 µm²</td><td>0.0175 µm²</td><td>0.019–0.020 µm²</td></tr>
<tr><td>性能功耗比提升 (PPW)</td><td>+15% vs Intel 3</td><td>+30% vs N3E</td><td>+10–15% vs N5</td></tr>
<tr><td>供电架构</td><td>背面供电 (PowerVia)</td><td>正面供电 (BSPDN 延后)</td><td>正面供电</td></tr>
<tr><td>量产时间</td><td>2025 Q4</td><td>2025 H2</td><td>2023–2024</td></tr>
<tr><td>良率</td><td>未知，但符合Intel量产标准</td><td>尚未符合量产标准，预计2025年年底量产</td><td>成熟制程，量产已久</td></tr>
</table>

<strong>附：Intel 制程与产品对比表</strong>

<table>
<tr><td>节点</td><td>关键技术</td><td>对应产品</td><td>状态</td></tr>
<tr><td>Intel 7</td><td>改进 10nm SuperFin</td><td>Alder Lake / Raptor Lake / Sapphire Rapids</td><td>量产</td></tr>
<tr><td>Intel 4</td><td>首次采用 EUV</td><td>Meteor Lake</td><td>量产</td></tr>
<tr><td>Intel 3</td><td>高密度库 + 改进 EUV</td><td>Granite Rapids / Sierra Forest</td><td>量产</td></tr>
<tr><td>Intel 20A</td><td>RibbonFET + 初版 PowerVia 验证</td><td>Arrow Lake（部分 tile）</td><td>技术验证节点</td></tr>
<tr><td>Intel 18A</td><td>RibbonFET + PowerVia 正式量产</td><td>Panther Lake / Clearwater Forest</td><td>量产</td></tr>
</table>

![06.png](images/06.png)<em>&#42;</em><em>2025 年 18A 晶圆在亚利桑那州 Fab 52 批量出炉，宣告 Intel </em><em>重返</em><em>先进制程赛道。</em>

## <strong>四</strong><strong>、</strong><strong>双重豪赌：GAA 与背面供电的背水一战</strong>

传统芯片的电源与信号都布在晶圆正面。随着线宽不断收缩、导线变细、电流密度飙升，IR drop 与信号干扰成为性能瓶颈。RibbonFET（GAA） 让晶体管实现了真正的三维包围式栅极控制，带来更好的漏电抑制与驱动能力；PowerVia 则把电源层搬到晶圆背面，让供电路径更短、更干净，大幅降低 IR drop 并释放正面布线密度。

在这样的背景下，Intel 在 18A 上选择了一次史无前例的“双重跨越”：同时导入 GAA（RibbonFET） 与 PowerVia 背面供电。其他厂商（其实，就台积电），选择了更为保守的策略，分小步快跑，先引入GAA，再引入背面供电。

然而，Intel等不起，在4年5个节点的压力下，Intel再次选择了risk taking，两项同节点并行量产。

这是一场工程师意义上的孤注一掷, 它冒险、激进、甚至疯狂，但也正是这一步，让 Intel 重新站回行业正中央。

虽然已经离开Intel多年，我依旧记得Intel的六大Discipline：Customer Orientation, Discipline, Quality, Risk Taking, Great Place to Work, and Results Orientation。 而这次冒险，让我再次看到了“Risk Taking”精神的回归。

## <strong>五</strong><strong>、那些年，Intel 的痛苦与救赎</strong>

从10nm 延迟，到广为诟病的14nm ++++++++, Intel 失去了整个行业的信任, 制程失败、利润暴跌、几十年来第一次亏损、连续裁员、管理层更迭，那是这家百年企业最灰暗的时刻。

Pat Gelsinger 在回归时说的第一句话是：”Great companies are able to come back from periods of difficulty and challenge and then come back stronger, better and more capable than ever, and that I believe is the opportunity at Intel, and I’m confident that this company has its best days in front of us, and I am looking forward to the opportunity to be part of that.”( 伟大的公司能够从困难和挑战时期中恢复过来，并且比以往任何时候都更强大、更优秀、更有能力地卷土重来，我相信这就是英特尔面临的机遇。我坚信这家公司最好的日子还在前方，我也期待有机会能成为其中的一部分。)

随后，便是他雄心壮志的计划，包括4年5个节点与各种大规模投资。然而，董事会并没有那么多耐心等待他的蓝图实现，在他上任仅仅三年多，尚未走完一代完整产品周期的时候，就将他赶下舞台。

今天，是他的继任者Lip-Bu Tan按下了18A量产的按钮。但对所有了解这段历史的人而言，这更像是Pat留在硅片上的信念，穿越时间，发出了迟到的回响。

## <strong>六</strong><strong>、回家的路</strong>

当Panther Lake的晶圆从Fab 52出炉，当Clearwater Forest通过最终验证，三年前那张被嘲笑的路线图，终于从PPT走向了现实。

尽管Intel离重回巅峰还有很长的路要走，现在就说“王者归来”为时过早，但这一次，它终于不再是望尘莫及的落后者，而是回到了同一张赛道的追赶者。

那个曾经的业界领袖，终于踏上了归家之路。纵然Pat未能亲自按下发布的按钮，但18A的历史性量产，已是对他的最大敬意。我相信，时代终将亲手偿还那个将信仰托付给技术与摩尔定律的男人的尊严！

我衷心希望，18A的成功，不只是一场技术的胜利，更是一次工程师精神的彻底回归。

<em>注：</em><em>文中部分图片及图表来自 Intel 官方公开资料，版权归 Intel Corporation 所有。本文仅用于信息分析与学术评论，不作商业用途。</em>

![01.png](images/01.png)

![02.jpg](images/02.jpg)

![04.jpg](images/04.jpg)
