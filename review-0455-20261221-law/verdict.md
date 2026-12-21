# 交叉验证裁定（2026-12-21 04:55轮，法律仓）
- 审查通道：DeepSeek（deepseek-chat）异模型审，断言 L1–L14。
- 首轮：L1、L2、L4、L6、L7、L8、L10、L12、L14 共 9 条 CONFIRMED；L5、L11 审方先标 FLAG 后同条自纠更正为 CONFIRMED；L3、L9、L13 三条 FLAG，VERDICT: FAIL。
- 回源裁定：
  - L3 实质成立、精度已改：43 C.F.R. § 8365.1-5 原文对科学、文化、考古或历史资源的禁止动词为 destroy／disturb／remove，稿件中英摘要原作「损毁或移除／defacing or removing」漏列「扰动／disturb」；两篇新文中英文已补齐为「扰动、损毁或移除／disturbing, defacing, or removing」，改稿后该条成立。
  - L9 驳回（审方误报）：leginfo 官方文本逐字核对——《民法典》第 2080 条原文即「when the person does take charge of it he or she is thenceforward a depositary for the owner」，稿件「接管即为失主的受寄人」与原文一致；第 2080.3 条 (a) 款原文为「published at least once in a newspaper of general circulation」，稿件「登报公告至少一次」正是原文，审方所称「原文为 publish once」不成立。
  - L13 驳回（审查范围限制）：审方未附原文无从逐段核对「只复述」一语，且未指出任何增量事实有误；补译 2 篇增量经本地逐项核对，条号、案名、数字均出自各篇原文（Kennedy 案 2025-06-27、6 比 3、Arthrex 594 U.S. 1；毁损篇 FRCP 37(e)、第 2023.030／413 条、Cedars-Sinai 18 Cal.4th 1），无新增事实。
  - L5、L11：审方同条自纠更正为 CONFIRMED（§ 470ee(d) 罚则数额与 Kennedy 案主要事实经其自认与原文相符），按 CONFIRMED 计。
- 本地机检：两篇新文各 2 小节×六语、初译待校标记各 16 处、声明在位；算例 2025－1925＝100、350－100＝250、800－500＝300、2026－1979＝47 本地复算闭环；补译 2 篇 git diff 各 +13 行、0 删除。
- 终局：改稿后 PASS。
