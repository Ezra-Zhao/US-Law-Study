# 2026-12-19 20:55轮 法律仓交叉验证裁定记录

- 审查通道：DeepSeek（deepseek-chat）异模型审，断言清单 L1–L12（全文见 deepseek-review.txt）。
- 结果：9 条 CONFIRMED（L8 审方先 FLAG 后自纠为 CONFIRMED）；3 条 FLAG（L4、L5、L7）均经一手源裁定为审方误报、驳回，稿件无改动，终局 PASS。

## L4 FLAG 裁定：驳回（审方误报）

- 审方主张：Felgenhauer v. Soni, 121 Cal.App.4th 445 (2004) 要求权利主张须基于「相信自己依法有权」的信念，而非仅无许可使用。
- 一手源核对：该案判决原文（FindLaw 全文，ca-court-of-appeal/1010360）开宗明义：「Here we hold that to establish a claim of right to a prescriptive easement, the claimant need not believe he or she is legally entitled to use of the easement.」并引 American Law of Property 说明 claim of right「means no more than that possession must be hostile, which in turn means only that the owner has not expressly consented to it by lease or license...」——与审方主张正好相反，稿件表述（只问有无许可、不问是否自认合法）与判决原文一致。
- 结论：稿件无误，不改稿。

## L5 FLAG 裁定：驳回（审方误报）

- 审方主张：Gilardi v. Hallam, 30 Cal.3d 317, 321–322 (1981) 不支持「地役被单独评估征税时才须缴税」的命题。
- 一手源核对：后续判例对 Gilardi 的通行引述即此命题——McLear-Gary v. Scott（加州上诉法院 2018 年公布判决，law.justia 全文）：「Unlike adverse possession, if taxes are not separately assessed to the area of property affected by the easement, the claimant need not show payment of taxes to establish a prescriptive easement. (Gilardi v. Hallam (1981) 30 Cal.3d 317, 322.)」；Mehdizadeh v. Mincer, 46 Cal.App.4th 1296, 1305 (1996) 同旨。稿件引注页码 321–322 与该引述一致。
- 结论：稿件无误，不改稿。

## L7 FLAG 裁定：驳回（审方误报）

- 审方主张：《民法典》第 813 条登记通知只产生推定、非「决定性证据（conclusive evidence）」。
- 一手源核对：leginfo 现行第 813 条原文逐字为：「The recorded notice is conclusive evidence that subsequent use of the land during the time such notice is in effect by the public or any user for any purpose ... is permissive and with consent in any judicial proceeding involving the issue ... whether any user has a prescriptive right in such land...」条文明文 conclusive evidence，审方「presumption」说与原文相反；条文另要求对公众以外使用人以挂号邮件送达、且不影响登记时已成熟的权利，稿件三点俱全。
- 结论：稿件无误，不改稿。

## 其余

- L8 经 leginfo 第 811 条原文复核：(4) 项为「When the servitude was acquired by enjoyment, by disuse thereof by the owner of the servitude for the period prescribed for acquiring title by enjoyment」，其期间即第 321 条的 5 年，稿件「成熟后连续 5 年完全不用可因不使用而消灭」与原文一致；审方亦自纠为 CONFIRMED。
- L1、L2 另经 leginfo 第 1007 条、第 321 条原文逐字核对一致（本轮写作前已核）。
- L3 经 Warsaw 判决通行引文核对（35 Cal.3d at 570 要素原文与「definite and certain line of travel」要求）一致。
- L10 算术经本地复算闭环：2025－2020＝5；2×52＝104；104×5＝520；5×365＝1,825；2023－2020＝3。
- 补译 2 篇 git diff 核对：各 +15 行、0 删除，原文只增不删。
- 终局：PASS，无改稿。
