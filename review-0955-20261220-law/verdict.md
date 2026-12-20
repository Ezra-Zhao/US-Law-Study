# 2026-12-20 09:55轮 交叉验证裁定（法律仓）

- 审方：DeepSeek（deepseek-chat）异模型审，清单 L1–L14（prompt.txt / deepseek-review.txt 同目录存档）。
- 范围：新文 2 篇（生前信托怎么办、生前信托与遗嘱认证规避法地图）＋补译 2 篇（Koontz 案例分析、离婚后子女搬迁法地图），共 4 篇。
- 结果：14 条全部 CONFIRMED、零 FLAG，稿件无改动。
- 本地复算：虚构算例 900,000 − 500,000 ＝ 400,000，python3 复算输出 400000，闭环；认证计费基数为总值 900,000（L5）。
- FLAG 裁定：无 FLAG，无需一手源裁定、无驳回项。

## 逐条结论

- L1 CONFIRMED — 加州《遗嘱认证法典》第 6300 条起承认倒灌遗嘱（pour-over will）。
- L2 CONFIRMED — 第 13100 条小额宣誓书上限 184,500 美元（2022-04-01 起、三年物价调整）、只及动产。
- L3 CONFIRMED — 第 13151 条主要住宅简化申请上限 750,000 美元（2025-04-01 生效）、仍须法院申请。
- L4 CONFIRMED — 第 10800、10810 条法定费用按遗产总值计、非净值。
- L5 CONFIRMED — 算例 900,000−500,000＝400,000 净值、计费按 900,000 总值。
- L6 CONFIRMED — 无联邦信托法典；grantor trust 规则为 IRC 第 671–679 条。
- L7 CONFIRMED — UTC（2000）三十多州采用、加州不在其列；加州信托法在《遗嘱认证法典》第 9 编第 15000 条起。
- L8 CONFIRMED — 倒灌遗嘱靠 Uniform Testamentary Additions to Trusts Act、绝大多数州采用、加州版第 6300 条起。
- L9 CONFIRMED — 加州可撤销 TOD 契据第 5600 条起、只有部分州有；加州为社区财产州。
- L10 CONFIRMED — 第 13100 条宣誓书须等死亡满 40 天（第 13101 条要素）、只管动产；主要住宅走第 13151 条、750,000 美元（2025-04-01 起）。
- L11 CONFIRMED — Koontz, 570 U.S. 595 (2013)，5 比 4，Alito 多数／Kagan 异议，约 15 英亩／约 3.7 英亩，金钱征收与拒发许可同受 Nollan/Dolan、不及一般税收、发回未直判赔；Sheetz (2024) 扩及立法性收费。
- L12 CONFIRMED — Burgess, 13 Cal.4th 25 (1996) 与 LaMusga, 32 Cal.4th 1072 (2004) 的加州推定路线（先证损害后衡量）；加州坐标 Fam. Code § 7501 与 § 3400 起 UCCJEA。
- L13 CONFIRMED — Tropea, 87 N.Y.2d 727 (1996) 纽约无推定、直称最佳利益；多州书面通知常见 30–60 天。
- L14 CONFIRMED — PKPA 为 28 U.S.C. § 1738A（完全诚信与信用）；UCCJEA 母州六个月、原令州专属持续管辖。

## 终局

PASS。两篇新文与两篇补译均通过异模型审；本轮未 commit/push、未改 README（按任务分工）。
