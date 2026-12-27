# SpecAxis · TOR Compare Community

## Portfolio demo — Orbit Lab V3 Beta (27 December 2026)

[Try Orbit Lab V3 (public beta)](https://specaxis-orbit-lab-v3-test.hospitableperiwinkle16.chatgpt.site) · [User guide / คู่มือ (TH / EN / 中文 / हिन्दी)](docs/Orbit_Lab_V3_User_Guide.md)

Interactive engineering workbench: synthetic TOR comparison, input validation, evidence review and CSV export, plus CCTV bandwidth/storage/PoE estimates. 24/24 source-level functional cases passed; live mobile visual QA remains open. Use synthetic data only; independent manufacturer verification and qualified review are required before actual work.

[Anonymous usability feedback](https://docs.google.com/forms/d/e/1FAIpQLSclzSgcv4sac0lIoQgwZMb4F3C5l-E6Njus9-3kBd3a7n_hVg/viewform) · [Report a bug](https://github.com/sanekramth-sys/specaxis-community/issues)

This separate portfolio demonstration does not replace TOR Compare Free Beta v2.4.2. No private commercial source is included here.


## Current release: v2.4.2 Free Beta — 25 December 2026

[Download v2.4.2 Free Beta](https://drive.google.com/file/d/1SsQHit5kehugrQi2-RpLame6Pxgxx878/view) · [View exact v2.4.2 HTML source](free-beta/SpecAxis_TOR_Compare_v2.4.2_Free_Beta.html)

Reported stale-OK scenario fixed; targeted tests for value/evidence/rule/model changes, Compare, Report, CSV, printed PDF, and reload passed. This remains evaluation-only with synthetic data; independently verify official specifications. SHA-256 `44d2032405c1d9470f18d5ff3aeb3f5fd3682c2d2ea3087d029843c4d0461385`.

**ไทย:** รุ่น v2.4.2 แก้กรณี OK ค้างที่พบและผ่านการทดสอบเฉพาะจุด โปรดดาวน์โหลดใหม่ ใช้ข้อมูลสมมติเท่านั้น ขออภัยในความไม่สะดวก

**中文：** v2.4.2 已修复已报告的旧 OK 问题并通过针对性测试。仅用模拟数据。对此造成的不便深表歉意。

**हिन्दी:** v2.4.2 में रिपोर्ट किया गया पुराना OK दोष ठीक किया गया और लक्षित परीक्षण सफल रहे। केवल काल्पनिक डेटा का प्रयोग करें। असुविधा के लिए क्षमा चाहते हैं।

## Historical warning: superseded v2.4

> [!CAUTION]
> **We apologize for the issue and any inconvenience. ขออภัยสำหรับข้อผิดพลาดและความไม่สะดวกครับ。对此问题造成的不便，我们深表歉意。इस समस्या और असुविधा के लिए हम क्षमा चाहते हैं।** [Known issue and tracking / รายงานปัญหา](https://github.com/sanekramth-sys/specaxis-community/issues/1)
>
> **Known issue — Free Beta v2.4 (25 December 2026):** After editing a value, evidence/source, or TOR rule, a previously accepted OK status may remain on comparison/report views even when the new suggestion is FAIL. For example, changing 123 W to 60 W against a 100 W minimum reproduced this issue with synthetic data. **For evaluation with synthetic data only. Do not rely on OK/FAIL or exported reports for customer submissions, procurement, or compliance decisions; recheck official documents independently.** The specific reproduced issue is fixed in v2.4.2. Do not use the superseded v2.4 for real project decisions.
>
> **คำเตือนสำคัญ:** หลังแก้ค่า แหล่งหลักฐาน หรือเกณฑ์ TOR สถานะ OK เดิมอาจค้างแม้ผลแนะนำใหม่เป็น FAIL (ทดสอบ 123W→60W เมื่อเกณฑ์ขั้นต่ำ 100W) ให้ใช้ข้อมูลสมมติเพื่อทดลองเท่านั้น ห้ามนำสถานะหรือรายงานไปใช้ตัดสินใจจัดซื้อ ส่งลูกค้า หรือรับรอง TOR โดยไม่ตรวจสอบเอกสารทางการเอง กรณีที่พบแก้ใน v2.4.2 แล้ว
>
> **重要提示：** 编辑数值、证据来源或 TOR 规则后，先前的 OK 状态可能仍显示，即使新建议为 FAIL。仅使用模拟数据评估；不得依赖状态或报告进行采购、客户提交或合规判断。请独立核对官方资料。已报告问题在 v2.4.2 中修复。
>
> **महत्वपूर्ण चेतावनी:** मान, साक्ष्य स्रोत या TOR नियम बदलने के बाद पहले का OK परिणाम बना रह सकता है, भले नया सुझाव FAIL हो। केवल काल्पनिक डेटा से परीक्षण करें। खरीद, ग्राहक रिपोर्ट या अनुपालन निर्णय के लिए परिणाम पर निर्भर न करें; आधिकारिक दस्तावेज़ स्वतंत्र रूप से जाँचें। रिपोर्ट किया गया दोष v2.4.2 में ठीक किया गया।

[Try the Free Beta](https://sites.google.com/view/specaxis-demo-hub) · [User guide — 4 languages](https://docs.google.com/document/d/1geRkLQ9m7s2jcNypqo3qxot6gT9YZc7RDoCwQOaugiE/view) · [Anonymous feedback](https://docs.google.com/forms/d/e/1FAIpQLSclzSgcv4sac0lIoQgwZMb4F3C5l-E6Njus9-3kBd3a7n_hVg/viewform)

## English
SpecAxis v2.4.2 is a free beta browser-based workspace for technical presales, system integrators and engineering teams. Compare up to three models against a TOR or datasheet, record evidence, distinguish OK / Fail / Unverified and blank fields, and export project or report data. Start with the supplied synthetic demo. Download the standalone HTML and open it in your browser; no account or payment is required. This repository includes the exact standalone v2.4 and v2.4.2 Free Beta sources for inspection, as authorized by the project owner. Internal development versions and other project sources are not included.

Please report bugs via Issues or the anonymous form. Include version, device/browser, language, steps, expected and actual result. Use only hypothetical data: never post confidential TORs, customer documents, account info or access keys. Beta results are not a certification of compliance; independently verify official specifications and all real-project conclusions. Chinese/Hindi localization still requires native review. No guarantee across untested devices. 

## ภาษาไทย
SpecAxis v2.4.2 รุ่นทดลองฟรีสำหรับทีม Presales, SI และวิศวกร ใช้เปรียบเทียบ TOR กับ Datasheet สูงสุด 3 รุ่นในตารางเดียว บันทึกหลักฐาน แยก OK / Fail / Unverified และช่องว่าง รวมทั้งส่งออกข้อมูลโครงการและรายงาน เปิดไฟล์ HTML ในเบราว์เซอร์ ไม่ต้องสมัครหรือชำระเงิน เริ่มด้วยข้อมูลตัวอย่างสมมติ รายงานบั๊กผ่าน Issues หรือแบบฟอร์มโดยระบุรุ่น อุปกรณ์ เบราว์เซอร์ ภาษา ขั้นตอน ผลที่คาดและผลจริง ห้ามส่งข้อมูลลูกค้าหรือเอกสารลับ โปรแกรมยังเป็นเบต้า ไม่ใช่หนังสือรับรองความสอดคล้อง กรุณาตรวจผลและเอกสารทางการเองเสมอ

## 简体中文
SpecAxis v2.4.2 是面向售前工程、系统集成与技术团队的免费测试版。最多比较三种型号，记录证据，区分 OK、Fail、Unverified 和空白字段，并导出项目或报告数据。下载 HTML 文件并在浏览器中打开，无需注册或付款。请先使用模拟数据。通过 Issues 或匿名表单提交问题与建议，请勿上传客户资料、机密文件或个人数据。测试结果不是合规认证；真实项目必须由负责人员独立审核。中文翻译仍待母语审校。

## हिन्दी
SpecAxis v2.4.2 तकनीकी प्री-सेल्स, सिस्टम इंटीग्रेटर्स और इंजीनियरिंग टीमों के लिए निःशुल्क बीटा है। तीन तक मॉडल की तुलना करें, साक्ष्य दर्ज करें, OK / Fail / Unverified और खाली फ़ील्ड को अलग पहचानें और रिपोर्ट या प्रोजेक्ट डेटा निर्यात करें। HTML फ़ाइल डाउनलोड कर ब्राउज़र में खोलें; खाता या भुगतान आवश्यक नहीं है। केवल नमूना डेटा से शुरू करें। Issues या अनाम फ़ॉर्म में सुझाव दें; गोपनीय दस्तावेज़, ग्राहक या व्यक्तिगत जानकारी साझा न करें। वास्तविक प्रोजेक्ट के निष्कर्ष स्वतंत्र रूप से जाँचें; यह अनुपालन प्रमाणपत्र नहीं है। हिंदी अनुवाद की मूल-भाषी समीक्षा लंबित है।

## Free Beta source / โค้ด Free Beta / 免费测试版代码 / निःशुल्क बीटा स्रोत

[Historical v2.4 standalone HTML source — known issue](free-beta/SpecAxis_TOR_Compare_v2.4.html). Download the HTML file and open it locally. The file matches the previously published beta byte-for-byte (SHA-256 `e0193090005fcc54ff2cd3430c982073b62ee03b60291de10cc8bdd9cae2addc`).

เฉพาะซอร์ส HTML รุ่น Free Beta v2.4 และ v2.4.2 เท่านั้น ไม่รวมโค้ดรุ่นพัฒนาและไฟล์ภายใน • 仅公开 v2.4 和 v2.4.2 免费测试版 HTML，不包含内部开发文件 • केवल v2.4 और v2.4.2 का निःशुल्क बीटा HTML, आंतरिक स्रोत शामिल नहीं।

This public repository contains community documentation, issue templates, release notes and the standalone v2.4 and v2.4.2 Free Beta files only. No open-source license is claimed or granted here; please respect applicable copyright and GitHub's terms. No private project data, unreleased versions or credentials are included. 
