# 2026-12-19 18:55轮 法律仓交叉验证裁定记录

- 审查通道：DeepSeek（deepseek-chat）异模型审，断言清单 L1–L14（全文见 deepseek-review.txt）。
- 结果：12 条 CONFIRMED；2 条 FLAG（L6、L12），均经一手源裁定为审方误报、驳回，稿件无改动，终局 PASS。

## L6 FLAG 裁定：驳回（审方误报）

- 审方主张：加州《刑法典》第 632 条 (d) 款的证据排除规则已于 2017-01-01 被废止，稿件表述过时。
- 一手源核对：加州立法信息网（leginfo.legislature.ca.gov）现行《刑法典》第 15 编第 1.5 章原文，第 632 条 (d) 款在位且文字为：「Except as proof in an action or prosecution for violation of this section, evidence obtained as a result of eavesdropping upon or recording a confidential communication in violation of this section is not admissible in any judicial, administrative, legislative, or other proceeding.」该条最近修正为 Stats. 2016, Ch. 855, Sec. 1 (AB 1671)，2017-01-01 生效——是修正而非废止，审方把「2017 年经 AB 1671 修正」误读为「2017 年废止」。
- 结论：稿件（常识篇与图谱篇六语）关于第 632 条 (d) 款证据排除的表述与现行原文一致，不改稿。

## L12 FLAG 裁定：驳回（审方误报）

- 审方主张：加州《政府法典》第 68093 条的里程费只按单程（one way）计算，稿件「actually traveled」表述有误。
- 一手源核对：leginfo 现行第 68093 条原文为：「witness' fees for each day's actual attendance, when legally required to attend a civil action or proceeding in the superior courts, are thirty-five dollars ($35) a day and mileage actually traveled, both ways, twenty cents ($0.20) a mile.」（Stats. 2002, Ch. 784, Sec. 207 修正，2003-01-01 生效。）条文明文 both ways（往返），审方「one way only」与原文相反；且本轮补译增量只写「每日 35 美元加每英里 0.20 美元里程费」，未自创口径。
- 结论：稿件无误，不改稿。

## 其余

- L14 算术经本地复算闭环：18×20＝360 秒＝6 分钟；360×2＝720 秒＝12 分钟；12×30＝360 分钟＝6 小时。
- 补译 2 篇 git diff 核对：各 +14 行、0 删除，原文只增不删。
- 终局：PASS，无改稿。
