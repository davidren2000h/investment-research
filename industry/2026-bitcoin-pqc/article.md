# <strong>从PQC迁移谈比特币的生存危机：这一次可能真的不一样了</strong>

![01.png](images/01.png)

<strong>一句话摘要</strong>

加速向PQC迁移已经成为业界共识，比特币却很难形成一套得到广泛共识、能够妥善处理历史遗留资产的迁移方案，而这，并不取决于量子计算机究竟什么时候能够造出来或者AI什么时候能够攻破椭圆曲线密码学。

## <strong>前言</strong>

![03.png](images/03.png)2026年12月2日，Anthropic与Amazon、Apple、Cloudflare、Google、Microsoft、OpenAI和Oracle等七家科技巨头罕见地发表了一份联合声明，明确支持美国政府关于向后量子密码学（Post-Quantum Cryptography，简称PQC）迁移的指导意见，并呼吁各类组织尽快加速这一迁移进程。八家在云计算、人工智能、操作系统和互联网基础设施领域存在激烈竞争的科技公司，在同一个安全问题上公开达成一致，这件事情的确罕见。与此同时，美国国家安全局（NSA）发布了要求立即加速PQC迁移的通告，白宫国家网络总监办公室、NSA和美国网络安全与基础设施安全局（CISA）也发表联合声明，确认多家美国前沿AI企业近期向政府披露了影响部分现有密码学安全性的研究发现。虽然这些发现尚未被官方认定为广泛而迫在眉睫的攻击威胁，但对于整个科技行业而言，原有的密码学迁移时间表显然需要重新审查。

与此同时，比特币价格也出现了大幅下跌，市场上关于量子计算机和AI破解比特币的讨论再次升温。有人认为，量子计算机已经研究了几十年，至今仍然没有实现真正有实用价值的大规模计算，因此现在担心比特币的安全性为时尚早。

然而，作为一名在云计算大厂从事基础设施战略规划和服务器硬件路线图规划并实际参与PQC迁移规划的从业者，我看这个问题的角度有所不同。说实话，这几天我就因为PQC迁移的事情搞得焦头烂额，原本安排好的Roadmap要彻底重写，而且最关键的是，没人知道时间表。

未知，是最大的威胁。

## <strong>一、PQC并不是新鲜事物</strong>

![04.jpg](images/04.jpg) PQC，全称Post-Quantum Cryptography，即后量子密码学，其研究历史已经超过30年。

1994年，Peter Shor提出了著名的Shor算法，从理论上证明，只要拥有足够强大的量子计算机，人类就有可能高效解决大数质因数分解和离散对数问题。这意味着现代公钥密码学的两大支柱，即RSA和椭圆曲线密码学（ECC），都面临潜在的威胁。

密码学界很早就意识到了这个问题，并开始寻找不依赖于这些数学难题的新一代密码算法，其中一些数学基础甚至可以追溯到20世纪70年代。

2016年，美国国家标准与技术研究院（NIST）正式启动后量子密码学标准化工作，并在2022年公布首批选定的后量子密码算法。2024年8月13日，NIST正式发布了三个PQC标准：FIPS 203（ML-KEM）：用于密钥封装，基于模格密码学；FIPS 204（ML-DSA）：用于数字签名，基于模格密码学；FIPS 205（SLH-DSA）：用于数字签名，基于哈希函数。2025年，NIST又选定了基于纠错码的HQC作为ML-KEM的备用方案，以避免未来的密码学体系过度依赖同一种数学基础。

从Shor算法提出到首批PQC正式标准发布，花了30年的时间。然而，有了标准仅仅是第一步，对于云计算厂商的基础设施，真正艰难的迁移工作才刚刚开始。

## <strong>二、我所经历的PQC迁移规划</strong>

![05.jpg](images/05.jpg)早在2020年左右，我司已经开始了PQC迁移的讨论。2022年，PQC开始纳入我司的基础设施长期战略和服务器硬件路线图规划。之所以要这么早介入，是因为服务器硬件的开发周期非常长。在现代服务器架构中，密码学涉及的范围极广，包括Hardware Root of Trust（硬件信任根）、Secure Boot（安全启动）、Firmware Authentication（固件认证）、Device Attestation（设备可信证明）、芯片之间的安全通信、各种设备的密钥管理，以及固件更新和远程管理机制。尤其麻烦的是，这里面很多部分需要芯片设计、硬件加速模块以及底层固件的更新，而不是仅仅修改一下代码。而芯片的开发流程，通常以数年来计算，从定义需求、完成设计、流片，到验证、量产，再到最终部署到数据中心，四五年是常见的周期。

在过去几年里，随着PQC标准逐步成熟，业界都在制定相应的技术迁移路线图，计划通过未来几代硬件产品逐步完成向新密码学体系的过渡。这些时间表综合考虑了技术成熟度、芯片开发周期、供应商路线图、产品验证以及部署成本。

这一切原本有着一份合理的时间表，但最近的事态发展把一切都打乱了。

## <strong>三、AI打乱了时间表</strong>

在过去，发展PQC主要是担心量子计算硬件的发展。尽管量子计算机的进展难以准确预测，但至少还有相对明确的工程指标可以跟踪。

然而，AI来了，它的威胁却走了一条不同的路径：当AI能够发现全新的经典数学攻击算法，那么密码学突破就不再需要等待量子计算机的成熟。而过去的迁移规划，是建立在量子计算机还有很长的路要走这一假设之上，但今天，AI给了另一条可能的路径。

所以这也是我最近工作量徒增的原因。原本计划好的Roadmap，现在彻底被打乱了。还在开发过程的产品，需要加速引入PQC。即将发布的产品，大家在吵要不要推迟上市以增加PQC的支持。那些早就部署了多年的产品，则需要制定相应的Mitigation Plan。

问题的关键在于，尽管没人知道什么时候能造出量子计算机，什么时候AI能突破椭圆曲线，但云计算的基础设施必须从现在开始就做好准备，以至于当这一天正式到来的时候，能有所防范。

然而，对于云计算大厂而言，无论这件事情有多麻烦，至少存在一个解决问题的机制。大家可以吵具体的计划，但最后总能找到人拍板，最终甚至可以由CEO拍板，比如老萨、劈柴等。有人拍板后，大家就可以执行，哪怕底下的工程师依旧相信量子计算机三十年内不可能实现。

<strong>那么，我们现在来看一下比特币：谁来拍板呢？</strong>

## <strong>四、比特币的困境：换一把锁</strong><strong>是可能的</strong><strong>，</strong><strong>但</strong><strong>处理旧锁难</strong>

![06.jpg](images/06.jpg)

其实中本聪早就考虑过密码学被攻破的可能性。2010年6月，比特币诞生仅一年半，一个叫llama的用户就在BitcoinTalk论坛上发帖讨论，如果有一天量子计算机破解了比特币使用的数字签名算法，该怎么办？7月10日，中本聪回复说，如果事情突然发生，确实很棘手；但如果威胁是逐渐出现的，比特币就有机会提前迁移到更强的签名算法。他甚至提出了一个具体方案：用户第一次运行升级后的客户端时，软件自动创建一笔向自己付款的交易，将原有的比特币转移到受新算法保护的地址。

这个方案在工程上是合理的，但有三个前提：有足够的迁移时间，比特币社区能够就升级方案达成共识，以及原有的持币者能够主动完成迁移。

十六年后的今天，这三个前提都面临着挑战。

比特币使用的ECDSA和Schnorr数字签名算法都建立在secp256k1椭圆曲线之上。早期比特币大量采用P2PK（Pay to Public Key）的交易方式，直接将公钥记录在区块链上。这意味着包括大量被认为属于中本聪的比特币在内的早期挖矿奖励，即使十几年没有发生任何交易，其公钥也早已公开。一旦椭圆曲线离散对数问题能够被高效解决，攻击者就可以通过公钥计算出私钥，从而转走这些比特币。

比特币后来广泛采用的P2PKH（Pay to Public Key Hash）则多了一层保护，它将公钥隐藏在哈希值后面，只有在花费比特币时才需要公开公钥。但这也不是一劳永逸的解决方案，一旦公钥因为交易而暴露，继续受同一公钥保护的资产仍然面临同样的风险。如果攻击速度足够快，甚至可能在合法迁移交易得到确认之前就发生资产盗取。2021年引入的Taproot更是直接将经过调整的椭圆曲线公钥记录在链上。根据BIP-361提案引用的数据，截至2026年3月1日，超过34%的比特币已经暴露了公钥。

现在我们假设比特币社区顺利达成共识，引入了一套足够安全的PQC签名算法。那么，那些永远无法完成迁移的比特币怎么办？比特币已经存在了十几年，有人丢失了私钥，有人已经去世且没有留下私钥，也有人只是打算长期持有，几十年都不准备动用自己的财富。区块链无法区分这些情况，更不可能替这些用户自动完成迁移。

这时候，比特币社区的选择，每一条路径都很棘手：

- 继续允许旧签名算法，一旦算法被攻破，就可能有大量历史资产被攻击者盗取。

- 设定迁移截止日期，冻结未完成迁移的资产，却可能剥夺合法持有者原有的财产权利。

- 引入额外的所有权证明机制，但并不是所有历史钱包都能提供独立于旧签名算法的有效证据，尤其是早期的P2PK资产。

这些问题并不是我凭空想象出来的。目前比特币社区已经有相关的技术提案，包括BIP-360和BIP-361，分别涉及抗量子交易输出结构、逐步淘汰旧签名算法以及历史资产的安全恢复机制。但提出技术方案和达成全网共识是两回事。

比特币当初最吸引人的地方是什么？Your keys, your coins。这是比特币赖以生存的基石。没有政府，没有银行，没有任何机构能够随意冻结你的资产，只要你拥有私钥，就可以按照协议支配自己的财富。可现在，为了维护整个比特币系统的安全，社区可能不得不决定是否冻结那些没有完成迁移的资产。而比特币当初存在的意义，恰恰是不希望任何机构拥有这样的权力。即使中本聪本人今天重新出现，他也只有个人威望，没有任何协议赋予他的最终决策权。

况且，如果密码学真的被攻破，中本聪如何证明他是中本聪呢？毕竟，我们认识的中本聪，只是一个签名而已。

![07.jpg](images/07.jpg)

<strong>这才是我认为比特币面临的真正危机：它引以为傲的去中心化机制，现在可能成为它在有限时间内完成一次生存攸关的规则变更的最大障碍。</strong>

## <strong>五、银行体系和其他加密货币会怎样？</strong>

有人会问，如果现有密码学被攻破，整个金融行业都会受到影响，为什么单独担心比特币？

假设有一天现代公钥密码学被彻底攻破，银行当然也会受到严重冲击。互联网金融系统可能不得不暂时关闭，银行需要更换算法、更新设备、重新核对账本。极端情况下，银行甚至可以暂时退回几十年前的运营模式，客户带着身份证明去银行柜台办理业务。这个过程虽然痛苦，代价也极其巨大，但银行依然存在恢复运营的路径。在现代密码学诞生之前，银行已经存在了几百年。即便当前这种便捷的身份验证技术失效，银行依旧有可能回到传统的面对面经营模式，尽管这个转变可能很痛苦。

而比特币则做不到。如果合法持有者和攻击者都能够生成符合协议要求的数字签名，区块链本身就无法判断谁才是真正的资产所有者。如果最终不得不引入人为裁决机制来重新确认资产归属，那么比特币实际上又重新引入了它当初试图摆脱的制度信任。

那么其他加密货币呢？目前看起来可能要好一点，原因是他们有比特币没有的中心化能力，尽管这些能力不能和银行相比。

比如以太坊（Ethereum），同样大量使用椭圆曲线密码学，其面临的技术风险和比特币一样。但以太坊有基金会、相对明确的核心开发团队和协议升级机制，也已经制定了抗量子迁移路线图。Solana等其他主流公链同样拥有相对集中的技术协调机制。虽然这些加密货币也需要面对历史遗留资产的问题，但至少在推动技术升级和协调社区决策方面，它们拥有比特币更有利的组织条件。

USDC、USDT等中心化发行的稳定币则更接近传统金融体系。发行方拥有冻结资产、重新发行代币等管理能力，在满足相应条件的情况下，可以通过链外证据确认资产归属，为受影响的用户提供一定程度的补救措施。

这些中心化机制过去经常被比特币支持者视为缺陷，现在反而可能成为应对密码学危机的优势。

因此，这次危机考验的，是能否在原有密码学体系失效之后，如何完成技术迁移、协调利益冲突以及恢复资产所有权。

<strong>银行有制度兜底，其他一些加密货币至少有相对明确的升级协调机制，而比特币最难解决的问题，恰恰来自它最引以为傲的设计理念：真正的去中心化。</strong>

## <strong>六、结论</strong>

综上所述，笔者并不认为AI明天就会攻破secp256k1，或者2029～2030年一定会出现能够破解比特币的量子计算机。我其实也同意在未来三十年都可能不会出现具有这种攻击能力的量子计算机，但今天这个问题的关键与这两点无关，它是：

第一，加速向PQC迁移已经成为业界共识。

第二，比特币目前尚未形成一套得到广泛共识、能够妥善处理所有历史遗留资产的迁移方案。

这两个判断并不依赖于任何具体的密码学突破时间表。

在安全工程中，有一个重要的概念叫Cryptographic Agility（密码学敏捷性），指的是一个系统能够在密码学算法、协议或安全要求发生变化时，及时完成相应调整的能力。

对于比特币而言，仅有密码学敏捷性还不够，它还需要具备治理敏捷性，即当外部风险发生变化时，整个系统能够及时形成决策，并推动这些决策得到执行。而这个，恰恰受到比特币最引以为傲的去中心化治理机制的制约。

<strong>所以，这一次，可能真的不一样了。</strong>

声明：笔者目前并不持有比特币，也没有任何与比特币相关的多头或空头仓位。尽管笔者对比特币的未来持悲观态度，但也没有胆量仅凭上述判断就直接做空比特币。本文纯粹是基于笔者多年来参与PQC相关产业规划的工作经验，以及对公开资料的分析所形成的个人观点。。

## <strong>参考资料</strong>

1. NIST — <a href="https://csrc.nist.gov/projects/post-quantum-cryptography/workshops-and-timeline?utm_source=chatgpt.com">Post-Quantum Cryptography: Workshops and Timeline（后量子密码学标准化历史）</a>

2. NIST — <a href="https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards?utm_source=chatgpt.com">NIST Releases First 3 Finalized Post-Quantum Encryption Standards（2024年发布首批三项PQC正式标准）</a>

3. NIST — <a href="https://csrc.nist.gov/news/2025/hqc-announced-as-a-4th-round-selection?utm_source=chatgpt.com">HQC Announced as a 4th Round Selection（2025年选定HQC作为备用密钥封装算法）</a>

4. CHIPS Alliance — <a href="https://github.com/chipsalliance/Caliptra?utm_source=chatgpt.com">Caliptra：硬件信任根开源项目及技术文档</a>

5. NSA — <a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/?utm_source=chatgpt.com">NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems（2026年12月2日关于立即加速PQC迁移的通告）</a>

6. ONCD、NSA、CISA — <a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/?utm_source=chatgpt.com">Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities（关于密码学与AI最新进展的联合声明）</a>

7. BitcoinTalk — <a href="https://bitcointalk.org/index.php?topic=202.0&amp;utm_source=chatgpt.com">Major Meltdown（2010年中本聪参与的密码学危机讨论原帖）</a>

8. Satoshi Nakamoto — <a href="https://www.metzdowd.com/pipermail/cryptography/2009-January/014994.html?utm_source=chatgpt.com">Bitcoin v0.1 Released（2009年1月8日比特币首个版本发布邮件）</a>

9. Bitcoin Developer Documentation — <a href="https://developer.bitcoin.org/devguide/transactions.html?utm_source=chatgpt.com">Transactions（比特币交易、数字签名及公钥哈希验证机制）</a>

10. Bitcoin Improvement Proposals — <a href="https://bips.dev/341/?utm_source=chatgpt.com">BIP-341: Taproot</a>

11. Bitcoin Improvement Proposals — <a href="https://bips.dev/360/?utm_source=chatgpt.com">BIP-360: Pay-to-Merkle-Root</a>

12. Bitcoin Improvement Proposals — <a href="https://bips.dev/361/?utm_source=chatgpt.com">BIP-361: Post Quantum Migration and Legacy Signature Sunset（后量子迁移与旧签名算法淘汰提案）</a>

13. Ethereum Foundation — <a href="https://blog.ethereum.org/2026/11/23/pqai-0?utm_source=chatgpt.com">PQAI #0: Preparing Ethereum for a Post-Quantum, Post-AI World（以太坊后量子及后AI时代的准备工作）</a>

14. Ethereum Foundation — <a href="https://pq.ethereum.org/?utm_source=chatgpt.com">Post-Quantum Ethereum（以太坊后量子密码学迁移路线图）</a>

15. Anthropic, December 2, 2026 — <a href="https://www.anthropic.com/news/joint-statement-post-quantum-cryptography?utm_source=chatgpt.com">Joint Statement on Transition to Post-Quantum Cryptography</a>

16. OpenAI, December 2, 2026 — <a href="https://openai.com/index/joint-statement-post-quantum-cryptography/?utm_source=chatgpt.com">Joint Statement on Transition to Post-Quantum Cryptography</a>

![02.jpg](images/02.jpg)
