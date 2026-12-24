# KSR International Co. v. Teleflex Inc., 550 U.S. 398 (2007) 案例分析——一个踏板专利如何改写了显而易见性

> 本篇解决什么问题：当联邦巡回上诉法院用僵硬的「教导—建议—动机」检验替发明人守住了一个组合专利，最高法院为什么一致推翻、并顺带重写了全美显而易见性的问法？本篇按事实、程序、三处巡回错误与判决收口四节拆解 KSR International Co. v. Teleflex Inc., 550 U.S. 398 (2007)，与备考篇《专利非显而易见性备考深挖》成对阅读。

## 一、事实：一只可调踏板、一颗传感器与第 4 项权利要求

### 中文

结论：本案争的不是新零件，而是把旧零件装到一个旧位置上算不算发明。依据与事实：涉案 Engelgau 专利为美国专利第 6,237,565 号，名称「带电子油门控制的可调踏板组件」，专利权人 Steven J. Engelgau，Teleflex 持有独占许可；其第 4 项权利要求把电子传感器装到可调汽车踏板的固定枢轴点上，使踏板位置信号能传给控制油门的电脑。背景是汽车油门正从拉线机械式转向电脑控制的电子式，市场上已有把传感器装上踏板的多条技术路线。Teleflex 指控 KSR 在自家踏板上加装电子传感器构成侵权，KSR 反击称第 4 项权利要求依 35 U.S.C. § 103 因显而易见而无效。实例意义：权利要求的每个要素都能在现有技术里找到对应物——可调踏板、固定枢轴、枢轴处装传感器——分工上这正是 Graham 框架第二步「差异」要量化的东西。易错点：Teleflex 是独占被许可人而非专利权人本人，叙述案件时不要写成它「发明」了踏板。

### English

Conclusion: the fight was not over a new part, but over whether putting old parts in an old place counts as invention. The patent in suit was U.S. Patent No. 6,237,565, "Adjustable Pedal Assembly With Electronic Throttle Control," naming Steven J. Engelgau as patentee; Teleflex held the exclusive license. Claim 4 combined an electronic sensor with an adjustable automobile pedal, mounting the sensor on the pedal's fixed pivot point so pedal position could be signaled to the computer controlling the throttle. The backdrop was the industry's shift from cable-actuated to computer-controlled throttles, with several prior-art routes for sensor placement already known. Teleflex accused KSR of infringement for adding an electronic sensor to its pedal; KSR countered that claim 4 was invalid for obviousness under 35 U.S.C. § 103. Every claim element had a prior-art counterpart — adjustable pedal, fixed pivot, pivot-mounted sensor — which is exactly what step two of Graham (differences) measures. Pitfall: Teleflex was the exclusive licensee, not the inventor.

### Español（初译待校）

Conclusión: no se discutía una pieza nueva, sino si colocar piezas viejas en un lugar viejo es invención. La patente en litigio era la n.º 6.237.565, «conjunto de pedal ajustable con control electrónico del acelerador», del titular Steven J. Engelgau; Teleflex tenía la licencia exclusiva. La reivindicación 4 combinaba un sensor electrónico con un pedal ajustable, montando el sensor en el punto de pivote fijo para transmitir la posición al ordenador del acelerador. El contexto era el paso de aceleradores por cable a aceleradores controlados por ordenador. Teleflex acusó a KSR de infracción por añadir un sensor a su pedal; KSR respondió que la reivindicación 4 era inválida por obvia según 35 U.S.C. § 103. Cada elemento tenía su equivalente en el arte previo. Error común: Teleflex era licenciatario exclusivo, no el inventor.

### 한국어（初译待校）

결론: 다툼은 새 부품이 아니라 옛 부품을 옛 위치에 붙이는 것이 발명인가였습니다. 대상 특허는 미국 특허 제6,237,565호 「전자 스로틀 제어를 갖춘 조절식 페달 조립체」로, 특허권자는 Steven J. Engelgau이고 Teleflex가 전용 실시권을 가졌습니다. 청구항 4는 전자 센서를 조절식 자동차 페달의 고정 피벗 지점에 달아 페달 위치 신호를 스로틀 컴퓨터에 보내는 결합입니다. 배경은 케이블식에서 컴퓨터 제어식 스로틀로의 전환이었습니다. Teleflex는 KSR이 자사 페달에 전자 센서를 붙여 침해했다고 주장했고, KSR은 청구항 4가 35 U.S.C. § 103상 자명해 무효라고 맞섰습니다. 모든 청구 요소는 선행기술에 대응물이 있었습니다. 흔한 실수: Teleflex는 발명자가 아니라 전용 실시권자입니다.

### Tiếng Việt（初译待校）

Kết luận: tranh chấp không nằm ở một bộ phận mới, mà ở việc gắn bộ phận cũ vào vị trí cũ có phải là sáng chế hay không. Bằng sáng chế liên quan là bằng Hoa Kỳ số 6.237.565, «cụm bàn đạp điều chỉnh có điều khiển ga điện tử», chủ bằng là Steven J. Engelgau; Teleflex giữ giấy phép độc quyền. Yêu cầu bảo hộ 4 kết hợp cảm biến điện tử với bàn đạp ô tô điều chỉnh được, gắn cảm biến tại điểm trục cố định của bàn đạp để truyền vị trí tới máy tính điều khiển ga. Bối cảnh là ngành ô tô chuyển từ ga kéo cáp sang ga điều khiển bằng máy tính. Teleflex cáo buộc KSR xâm phạm vì gắn cảm biến điện tử lên bàn đạp của mình; KSR phản bác rằng yêu cầu 4 hiển nhiên theo 35 U.S.C. § 103 nên vô hiệu. Mọi yếu tố đều có đối ứng trong kỹ thuật đã biết. Lỗi thường gặp: Teleflex là bên được cấp phép độc quyền, không phải nhà phát minh.

### हिन्दी（初译待校）

निष्कर्ष: विवाद नए पुर्ज़े पर नहीं था, बल्कि इस पर था कि पुराने पुर्ज़ों को पुरानी जगह पर लगाना आविष्कार है या नहीं। संबंधित पेटेंट अमेरिकी पेटेंट सं. 6,237,565, «इलेक्ट्रॉनिक थ्रॉटल नियंत्रण सहित समायोज्य पेडल असेंबली» था, पेटेंटधारी Steven J. Engelgau थे; Teleflex के पास अनन्य लाइसेंस था। दावा 4 इलेक्ट्रॉनिक सेंसर को समायोज्य ऑटोमोबाइल पेडल के स्थिर धुरी-बिंदु पर जोड़ता था ताकि पेडल की स्थिति थ्रॉटल कंप्यूटर तक पहुँचे। पृष्ठभूमि केबल-चालित से कंप्यूटर-नियंत्रित थ्रॉटल की ओर बदलाव था। Teleflex ने KSR पर अपने पेडल में इलेक्ट्रॉनिक सेंसर जोड़कर उल्लंघन का आरोप लगाया; KSR ने कहा दावा 4, 35 U.S.C. § 103 के तहत स्वयंसिद्ध होने से अमान्य है। हर दावाकृत तत्व का पूर्व-कला प्रतिरूप मौजूद था। सामान्य भूल: Teleflex आविष्कारक नहीं, अनन्य लाइसेंसी था।

## 二、程序：简易判决赢、巡回翻盘、最高法院再翻回来

### 中文

结论：三级法院走了「无效—有效之争—无效」的完整折返，折返点全在检验方法而不在事实认定。依据与程序：地区法院（密歇根东区联邦地区法院）按 Graham 框架审查踏板设计史与现有技术，准予 KSR 简易判决、认定第 4 项权利要求显而易见；联邦巡回上诉法院推翻，理由是地区法院分析不完整——没有严格适用「教导—建议—动机」（TSM）检验、没有找到文献中结合的明确动机，并认为存在实质事实争议、不得简易判决（其判决见 119 Fed. Appx. 282）。最高法院调卷审理：2006 年 11 月 28 日辩论、2007 年 4 月 30 日判决，相隔 153 天（本地复算），由 Kennedy 大法官执笔、全体一致，撤销联邦巡回判决并发回（reversed and remanded）。实例意义：最高法院明确认定，现有技术内容、权利要求范围与普通技术水平均无实质争议且显而易见性明显时，显而易见这个法律结论可以在简易判决阶段作出。易错点：判决用语是撤销并发回，不是笼统的「改判 KSR 全胜」——第 4 项权利要求显而易见的结论已经定死，发回只处理余项。

### English

Conclusion: the case zigzagged — invalid, contested, invalid — and every turn was about the test, not the facts. The District Court for the Eastern District of Michigan, applying Graham, granted KSR summary judgment that claim 4 was obvious. The Federal Circuit reversed (119 Fed. Appx. 282), faulting the district court for not rigorously applying the teaching-suggestion-motivation (TSM) test and holding that genuine issues of material fact precluded summary judgment. The Supreme Court granted certiorari, heard argument on November 28, 2006, and decided the case on April 30, 2007 — 153 days apart — in a unanimous opinion by Justice Kennedy, reversing the Federal Circuit and remanding. The Court confirmed that where the prior art's content, the claim's scope, and the level of skill are not in material dispute and obviousness is apparent, the legal conclusion of obviousness may be resolved on summary judgment. Pitfall: the disposition is "reversed and remanded"; the obviousness of claim 4 itself was settled.

### Español（初译待校）

Conclusión: el caso zigzagueó — inválida, discutida, inválida — y cada giro fue sobre el test, no sobre los hechos. El tribunal de distrito (Distrito Este de Míchigan) aplicó Graham y concedió el juicio sumario a KSR: la reivindicación 4 era obvia. El Circuito Federal revocó (119 Fed. Appx. 282) por no aplicar rigurosamente el test TSM y por existir cuestiones de hecho. El Tribunal Supremo oyó el caso el 28 de noviembre de 2006 y decidió el 30 de abril de 2007 — 153 días después — por unanimidad, con opinión de Kennedy: revocó al Circuito Federal y devolvió el caso. Cuando el contenido del arte previo, el alcance de la reivindicación y el nivel de habilidad no se discuten materialmente, la obviedad puede resolverse en juicio sumario. Error común: la fórmula es «revocado y devuelto»; la obviedad de la reivindicación 4 quedó decidida.

### 한국어（初译待校）

결론: 사건은 무효—다툼—무효로 지그재그했고, 전환점은 사실이 아니라 검사 방법이었습니다. 미시간 동부 연방지방법원은 Graham 틀을 적용해 청구항 4가 자명하다며 KSR의 약식판결을 인용했습니다. 연방순회항소법원은 TSM 검사가 엄격히 적용되지 않았고 실질적 사실 쟁점이 있다며 뒤집었습니다(119 Fed. Appx. 282). 대법원은 2006년 11월 28일 변론, 2007년 4월 30일 판결로 153일 간격(복산 완료), Kennedy 대법관의 만장일치 의견으로 연방순회 판결을 파기하고 환송했습니다. 선행기술의 내용, 청구 범위, 기술 수준에 실질적 다툼이 없고 자명성이 명백하면 자명성이라는 법률 판단은 약식판결 단계에서 내릴 수 있습니다. 흔한 실수: 주문은 「파기·환송」이며, 청구항 4의 자명성 자체는 확정됐습니다.

### Tiếng Việt（初译待校）

Kết luận: vụ án đi zigzag — vô hiệu, tranh cãi, vô hiệu — và mỗi khúc ngoặt đều về phương pháp xét, không phải sự kiện. Tòa quận (Khu Đông Michigan) áp dụng Graham và cho KSR thắng kiện rút gọn: yêu cầu 4 hiển nhiên. Tòa Phúc thẩm Liên bang lật lại (119 Fed. Appx. 282) vì tòa quận không áp dụng nghiêm ngặt phép thử TSM và cho rằng còn tranh chấp sự kiện trọng yếu. Tòa án Tối cao tranh luận ngày 28 tháng 11 năm 2006 và phán quyết ngày 30 tháng 4 năm 2007 — cách nhau 153 ngày — nhất trí, do thẩm phán Kennedy viết, hủy phán quyết của tòa liên bang và gửi trả lại. Khi nội dung kỹ thuật đã biết, phạm vi yêu cầu bảo hộ và trình độ kỹ năng không còn tranh chấp trọng yếu, kết luận hiển nhiên có thể được quyết ngay ở giai đoạn rút gọn. Lỗi thường gặp: phán quyết là «hủy và gửi trả»; tính hiển nhiên của yêu cầu 4 đã được quyết dứt điểm.

### हिन्दी（初译待校）

निष्कर्ष: मामला ज़िगज़ैग चला — अमान्य, विवादित, अमान्य — और हर मोड़ परीक्षण-विधि पर था, तथ्यों पर नहीं। जिला न्यायालय (मिशिगन पूर्वी जिला) ने Graham लागू कर KSR को संक्षिप्त निर्णय दिया: दावा 4 स्वयंसिद्ध था। संघीय सर्किट ने पलट दिया (119 Fed. Appx. 282) क्योंकि TSM परीक्षण कठोरता से लागू नहीं हुआ और तथ्य-विवाद बाकी थे। सर्वोच्च न्यायालय ने 28 नवंबर 2006 को बहस सुनी और 30 अप्रैल 2007 को — 153 दिन बाद — न्यायमूर्ति Kennedy के सर्वसम्मत मत से संघीय सर्किट को पलटकर मामला लौटाया। जहाँ पूर्व-कला की सामग्री, दावे का दायरा और कौशल-स्तर विवादित न हों, स्वयंसिद्धता का कानूनी निष्कर्ष संक्षिप्त निर्णय में दिया जा सकता है। सामान्य भूल: आदेश «पलटा और लौटाया» है; दावा 4 की स्वयंसिद्धता तय हो चुकी थी।

## 三、法院的三处纠正：问题不只看专利权人的、技师不只看同题文献、值得一试也有边界

### 中文

结论：联邦巡回的错不在用了 TSM，而在把 TSM 用成了只许看明示文字的笼子；最高法院逐项拆了三处。依据：其一，巡回只许看专利权人试图解决的问题——法院纠正：本领域已知的任何需求或问题都可提供组合理由，不限于专利权人自述的那个。其二，巡回假定普通技师只会看为解决同一问题而设计的文献——法院纠正：Asano 专利主攻的是恒定传动比问题，但它同时就是「带固定枢轴的可调踏板」的现成例子，熟悉物件常有超出其主要用途的明显用途，技师能像拼图一样把多篇教导拼起来。其三，巡回断言「值得一试」不能证明显而易见——法院纠正：当存在设计需求或市场压力、且已识别的解决方案数量有限又可预期时，普通技师有充分理由逐一尝试，成功即更像普通技能而非创新。此外法院还指出，防范后见之明的僵硬规则并不必要、也与先例不合。实例：传感器装哪儿这一问，Smith 教导别装脚垫、要装结构件，Rixon 的电线磨损问题又提示要装在不动的部位——最明显的不动点正是枢轴点，链条由现有技术自己给出。易错点：三处纠正都是「视野纠正」，不是降低证明标准——组合的明显理由仍须被指出、且分析须明示。

### English

Conclusion: the Federal Circuit's error was not using TSM, but caging it; the Supreme Court corrected three narrow moves. First, the Circuit looked only to the problem the patentee was trying to solve; the Court answered that any need or problem known in the field can supply a reason to combine. Second, the Circuit assumed a skilled artisan would consult only prior art designed to solve the same problem; the Court answered that Asano — aimed at the constant-ratio problem — was nonetheless an obvious example of an adjustable pedal with a fixed pivot point, that familiar items may have obvious uses beyond their primary purposes, and that artisans fit multiple teachings together like pieces of a puzzle. Third, the Circuit held a claim cannot be proved obvious merely by showing the combination was obvious to try; the Court answered that with a design need or market pressure and a finite number of identified, predictable solutions, pursuing the known options is likely ordinary skill, not innovation. The Court also rejected rigid prophylactic rules against hindsight. In the application, Smith taught mounting the sensor on the structure rather than the footpad, and Rixon's wire-chafing problem pointed to a nonmoving part — the most obvious such point being the pivot. Pitfall: these are corrections of vision, not a lowered burden; an apparent reason must still be articulated explicitly.

### Español（初译待校）

Conclusión: el error del Circuito Federal no fue usar el TSM, sino enjaularlo; el Tribunal corrigió tres movimientos. Primero: miró solo el problema que el titular intentaba resolver; cualquier necesidad conocida en el campo puede dar la razón de combinar. Segundo: supuso que el técnico solo consultaría arte previo diseñado para el mismo problema; Asano, dirigido al problema de la relación constante, era sin embargo un ejemplo obvio de pedal ajustable con pivote fijo, y los objetos familiares tienen usos obvios más allá de su fin principal. Tercero: negó que «obvio de intentar» pudiera probar la obviedad; con necesidad de diseño o presión de mercado y un número finito de soluciones identificadas y previsibles, intentarlo es habilidad ordinaria. También rechazó reglas rígidas contra la retrospección. Error común: se corrigió la visión, no se rebajó la carga de la prueba.

### 한국어（初译待校）

결론: 연방순회의 잘못은 TSM을 쓴 것이 아니라 그것을 우리에 가둔 것이었고, 대법원은 세 가지를 바로잡았습니다. 첫째, 특허권자가 풀려던 문제만 본 것 — 분야에 알려진 어떤 수요나 문제도 결합 이유가 됩니다. 둘째, 통상 기술자는 같은 문제를 풀기 위해 설계된 문헌만 본다고 가정한 것 — Asano는 정속비 문제를 겨냥했지만 고정 피벗을 가진 조절식 페달의 분명한 예시였고, 익숙한 물건에는 주된 용도를 넘는 분명한 용도가 있습니다. 셋째, 「시도해 볼 만하다」로는 자명성을 증명할 수 없다고 한 것 — 설계 수요나 시장 압력이 있고 식별 가능한 예측 가능한 해법이 유한하면, 아는 선택지를 시도하는 것은 혁신이 아니라 통상의 기술입니다. 사후 판단 방지를 위한 경직된 규칙도 배척했습니다. 흔한 실수: 시야의 교정이지 입증 기준의 완화가 아닙니다.

### Tiếng Việt（初译待校）

Kết luận: lỗi của tòa liên bang không phải là dùng TSM, mà là nhốt nó trong lồng; Tòa án Tối cao sửa ba điểm. Một: tòa chỉ nhìn vấn đề mà chủ bằng định giải quyết — bất kỳ nhu cầu hay vấn đề nào đã biết trong lĩnh vực cũng có thể là lý do kết hợp. Hai: tòa giả định kỹ thuật viên chỉ xem tài liệu được thiết kế cho cùng một vấn đề — Asano nhắm vào bài toán tỷ số không đổi, nhưng vẫn là ví dụ hiển nhiên về bàn đạp điều chỉnh có điểm trục cố định, và vật quen thuộc có những công dụng hiển nhiên ngoài mục đích chính. Ba: tòa nói «hiển nhiên để thử» không chứng minh được tính hiển nhiên — khi có nhu cầu thiết kế hay áp lực thị trường và số giải pháp xác định, dự đoán được là hữu hạn, việc thử các lựa chọn đã biết là kỹ năng thông thường. Tòa cũng bác bỏ các quy tắc cứng nhắc chống hậu kiến. Lỗi thường gặp: đây là sửa tầm nhìn, không phải hạ chuẩn chứng minh.

### हिन्दी（初译待校）

निष्कर्ष: संघीय सर्किट की भूल TSM का प्रयोग नहीं, उसे पिंजरे में बंद करना था; सर्वोच्च न्यायालय ने तीन संकीर्ण कदम सुधरे। पहला: उसने केवल पेटेंटधारी की समस्या देखी — क्षेत्र में ज्ञात कोई भी आवश्यकता या समस्या संयोजन का कारण बन सकती है। दूसरा: उसने माना कि तकनीशियन केवल उसी समस्या के लिए बने संदर्भ देखेगा — Asano स्थिर-अनुपात समस्या पर था, फिर भी स्थिर धुरी वाले समायोज्य पेडल का स्पष्ट उदाहरण था, और परिचित वस्तुओं के मुख्य उद्देश्य से परे स्पष्ट उपयोग होते हैं। तीसरा: उसने कहा «प्रयास करना स्वयंसिद्ध» से स्वयंसिद्धता सिद्ध नहीं होती — डिज़ाइन-आवश्यकता या बाज़ार-दबाव के साथ सीमित, पहचान योग्य, पूर्वानुमेय समाधान हों तो ज्ञात विकल्प आज़माना सामान्य कौशल है। पश्चदृष्टि-रोधी कठोर नियम भी खारिज हुए। सामान्य भूल: यह दृष्टि-सुधार है, प्रमाण-भार में ढील नहीं।

## 四、落到第 4 项权利要求：可预期结果收口与后世坐标

### 中文

结论：套回本案，结论几乎是被现有技术自己写好的——升级 Asano 踏板去配电子油门，是设计者面对市场变化的明显选择。依据：法院认定，当时把机械踏板改成电子踏板存在强烈的市场激励，现有技术已教导多种做法；从 Asano 出发，剩下的问题只是传感器装在哪里，而第 '936 号专利教导把传感器装在踏板装置上、Smith 教导不要装在脚垫而要装在结构上、Rixon 的电线磨损问题又排除会动的部位，于是固定枢轴点成为最明显的落点。Teleflex 未能指出任何反向教导，也未提出足以推翻结论的次要考量，法院遂认定第 4 项权利要求显而易见、简易判决并无不当。收口意义：KSR 之后，审查与诉讼的问法从「文献有没有明说要结合」变成「普通技师面对已知问题，有没有明显理由这样结合、结果是否可预期」；但 Graham 四步仍是必经之路（1966 年框架到 2007 年判决相隔 2007－1966＝41 年，本地复算）。加州坐标（单独注明）：本案是联邦专利案件、依 28 U.S.C. § 1338(a) 走联邦法院，加州法院与州法在本案中没有角色。易错点：不要把 KSR 读成「组合专利一律无效」——产生不可预期协同效果的组合，KSR 的可预期结果逻辑反而帮它过关。

### English

Conclusion: applied here, the prior art nearly wrote the answer — upgrading the Asano pedal for electronic throttles was the obvious move in a shifting market. The Court found a strong marketplace incentive to convert mechanical pedals to electronic ones and multiple prior-art methods for doing so; starting from Asano, the only question was where to mount the sensor, and the '936 patent taught putting a sensor on the pedal device, Smith taught mounting on the structure rather than the footpad, and Rixon's wire-chafing problem ruled out moving parts — leaving the fixed pivot point as the most obvious location. Teleflex showed no teaching away and no secondary considerations sufficient to dislodge the conclusion, so claim 4 was obvious and summary judgment proper. After KSR, the question is no longer "did the references say to combine?" but "was there an apparent reason for the skilled artisan to combine, with predictable results?" — while Graham's framework, 41 years old in 2007 (2007 − 1966 = 41), remains the required path. California note (separate): this was a federal patent case under 28 U.S.C. § 1338(a); California courts and law played no role. Pitfall: KSR does not doom combination patents — combinations yielding unexpected, synergistic results are helped, not hurt, by its predictability logic.

### Español（初译待校）

Conclusión: aplicado al caso, el arte previo casi escribió la respuesta: actualizar el pedal Asano para aceleradores electrónicos era la opción obvia en un mercado en cambio. Existía un fuerte incentivo de mercado para convertir pedales mecánicos en electrónicos y varios métodos previos; desde Asano, la única pregunta era dónde montar el sensor: la patente '936 enseñaba ponerlo en el dispositivo del pedal, Smith enseñaba montarlo en la estructura y no en la almohadilla, y el problema de desgaste de cables de Rixon excluía las partes móviles — quedaba el pivote fijo como lugar más obvio. Teleflex no mostró enseñanza en contra ni consideraciones secundarias suficientes, así que la reivindicación 4 era obvia. Tras KSR la pregunta es si había una razón aparente de combinar con resultados previsibles; el marco de Graham sigue vigente (2007 − 1966 = 41 años). Nota de California: caso federal según 28 U.S.C. § 1338(a), sin papel estatal. Error común: KSR no condena las patentes de combinación con efectos sinérgicos imprevistos.

### 한국어（初译待校）

결론: 본안에 적용하면 선행기술이 거의 답을 썼습니다. Asano 페달을 전자 스로틀용으로 업그레이드하는 것은 시장이 바뀌는 가운데 분명한 선택이었습니다. 기계식 페달을 전자식으로 바꾸려는 강한 시장 유인이 있었고 방법은 여러 가지가 알려져 있었습니다. Asano에서 출발하면 남은 문제는 센서를 어디에 다느냐뿐인데, '936 특허는 페달 장치에 센서를 다는 것을, Smith는 풋패드가 아닌 구조물에 달 것을 가르쳤고, Rixon의 전선 마모 문제는 움직이는 부위를 제외시켰습니다. 남은 가장 분명한 위치가 고정 피벗이었습니다. Teleflex는 반대 교시도, 결론을 뒤집을 2차 고려사항도 제시하지 못해 청구항 4는 자명했습니다. KSR 이후의 질문은 「문헌이 결합하라고 했는가」가 아니라 「통상의 기술자에게 분명한 결합 이유가 있었고 결과가 예측 가능했는가」이며, Graham 틀은 2007년에도 41년째(2007－1966＝41) 필수 경로입니다. 캘리포니아 좌표(별도 표기): 28 U.S.C. § 1338(a)의 연방 사건으로 주법의 역할은 없었습니다. 흔한 실수: 예측 불가능한 시너지를 내는 조합은 KSR 논리로 오히려 유리해집니다.

### Tiếng Việt（初译待校）

Kết luận: áp vào vụ án, kỹ thuật đã biết gần như tự viết ra đáp án — nâng cấp bàn đạp Asano cho ga điện tử là lựa chọn hiển nhiên trong một thị trường đang chuyển đổi. Có động lực thị trường mạnh để chuyển bàn đạp cơ sang điện tử và nhiều phương pháp đã biết; bắt đầu từ Asano, câu hỏi duy nhất là gắn cảm biến ở đâu: bằng '936 dạy gắn cảm biến lên thiết bị bàn đạp, Smith dạy gắn lên kết cấu chứ không phải mặt đạp, và vấn đề mòn dây của Rixon loại trừ các bộ phận chuyển động — điểm trục cố định là vị trí hiển nhiên nhất. Teleflex không chỉ ra được chỉ dạy ngược chiều hay cân nhắc phụ đủ mạnh, nên yêu cầu 4 hiển nhiên. Sau KSR, câu hỏi là liệu kỹ thuật viên có lý do rõ ràng để kết hợp với kết quả dự đoán được hay không; khung Graham vẫn là đường bắt buộc (2007 − 1966 = 41 năm). Ghi chú California: vụ án liên bang theo 28 U.S.C. § 1338(a), luật bang không có vai trò. Lỗi thường gặp: tổ hợp cho hiệu ứng hiệp đồng bất ngờ lại được logic KSR giúp đỡ.

### हिन्दी（初译待校）

निष्कर्ष: मामले पर लागू करें तो पूर्व-कला ने लगभग उत्तर स्वयं लिख दिया — बदलते बाज़ार में Asano पेडल को इलेक्ट्रॉनिक थ्रॉटल हेतु उन्नत करना स्पष्ट विकल्प था। यांत्रिक पेडलों को इलेक्ट्रॉनिक बनाने का प्रबल बाज़ार-प्रोत्साहन था और कई ज्ञात विधियाँ थीं; Asano से शुरू करने पर एकमात्र प्रश्न था कि सेंसर कहाँ लगे: '936 पेटेंट ने पेडल-युक्ति पर सेंसर सिखाया, Smith ने फुटपैड के बजाय संरचना पर लगाने को कहा, और Rixon की तार-घिसाव समस्या ने गतिशील भागों को हटा दिया — स्थिर धुरी-बिंदु सबसे स्पष्ट स्थान बचा। Teleflex न विपरीत शिक्षा दिखा सका, न पर्याप्त द्वितीयक विचार, अतः दावा 4 स्वयंसिद्ध था। KSR के बाद प्रश्न यह है कि क्या सामान्य तकनीशियन के पास पूर्वानुमेय परिणामों के साथ संयोजन का स्पष्ट कारण था; Graham ढाँचा 2007 में भी 41 वर्ष पुराना (2007 − 1966 = 41) अनिवार्य मार्ग बना रहा। कैलिफ़ोर्निया टिप्पणी (पृथक्): यह 28 U.S.C. § 1338(a) का संघीय मामला था; राज्य कानून की कोई भूमिका नहीं। सामान्य भूल: अप्रत्याशित सहक्रियात्मक परिणाम देने वाले संयोजनों को KSR तर्क सहायता करता है।

声明：个人学习笔记，不构成法律建议。

Disclaimer: Personal study notes only; not legal advice.
