# SpecAxis Orbit Lab V3 — User Guide

คู่มือใช้งาน | English | 简体中文 | हिन्दी

เว็บทดลอง / Public Beta: https://specaxis-orbit-lab-v3-test.hospitableperiwinkle16.chatgpt.site

## ภาษาไทย — ทดลองเครื่องมือวิศวกรรม

1. เปิดเว็บและเลือก “ทดลองเทียบ TOR ฟรี” กำหนดความละเอียดขั้นต่ำ 2/4/8 MP, ระยะ IR 0–500 เมตร (ช่วงจำลอง) และเงื่อนไข PoE

2. ค่า IR ว่าง ติดลบ เกินช่วงหรือไม่ใช่ตัวเลขจะถูกปฏิเสธและระงับผล/CSV จนแก้ให้ถูกต้อง กรอง All/FAIL/UNVERIFIED แล้วแตะสถานะเพื่อดูหลักฐานตัวอย่าง กด Reset เพื่อเริ่มใหม่

3. กด “ดาวน์โหลด CSV ทุกข้อ” จะได้ผลครบ 9 แถว ไม่ขึ้นกับตัวกรอง เป็นข้อมูลสมมติ ไม่ใช่ใบรับรองความสอดคล้องหรือเอกสารส่งลูกค้า

4. เลือก “คำนวณ CCTV / PoE” แล้วเลือก Retail 8, Office 16, Campus 64 หรือกรอกจำนวนกล้อง 1–256 (จำนวนเต็ม), bitrate 0.1–100 Mbps, วันจัดเก็บ 1–365 (จำนวนเต็ม), กำลัง 0–100 W ต่อกล้อง

5. ตรวจผล bandwidth Mbps, storage TB แบบ decimal และ PoE เผื่อ 25%; Campus ตัวอย่าง 64 กล้อง, 6 Mbps, 45 วัน, 15 W ให้ 384 Mbps, 186.62 TB, 1,200 W เป็นค่าประมาณ ตรวจอุปกรณ์และ overhead จริงก่อนใช้งาน

6. เลือก “ขอรับบริการออนไลน์” เพื่อดูช่องทาง Fastwork/เครื่องมือ Payhip. ส่งความเห็นในฟอร์มไม่เก็บอีเมลหรือ GitHub Issues (ไม่ส่งข้อมูลโครงการจริงหรือข้อมูลส่วนตัว) และเลือก QR สนับสนุนตามสมัครใจได้ โดยไม่ต้องจ่ายเงินเพื่อทดลอง

คำเตือน: ใช้ข้อมูลสมมติเท่านั้น ต้องตรวจ datasheet ผู้ผลิตและให้วิศวกรที่มีคุณสมบัติตรวจรับก่อนจัดซื้อ/ติดตั้ง; QR ให้ตรวจผู้รับในแอปธนาคารก่อนโอน

## English — Engineering tools

1. Open Free TOR comparison. Set minimum resolution (2/4/8 MP), IR range (0–500 m demo range) and required/optional PoE.

2. Empty, negative, out-of-range or nonnumeric IR is blocked; results/CSV remain unavailable until valid. Filter All/FAIL/UNVERIFIED and tap model status to inspect synthetic evidence. Reset to start over.

3. Download CSV (all criteria). All nine rows export regardless of the view filter. These are synthetic evaluation results, not a compliance certificate or customer submission.

4. Open CCTV / PoE calculator. Choose Retail 8, Office 16 or Campus 64, or enter integer cameras 1–256, bitrate 0.1–100 Mbps, integer retention 1–365 days and 0–100 W per camera.

5. Review bandwidth Mbps, decimal storage TB and PoE including 25% headroom. Example Campus 64 at 6 Mbps, 45 days and 15 W: 384 Mbps, 186.62 TB and 1,200 W. These are estimates.

6. Request online services through Fastwork or open Payhip tools. Use the anonymous feedback form or GitHub Issues; never submit confidential project records or personal data. The support QR is optional and payment is not required.

Use fictional data only. Independently check manufacturer datasheets and obtain qualified engineering approval before procurement or installation. Verify the banking recipient before transferring voluntary support.

## 简体中文 — 工程工具

1. 选择免费 TOR 对比，设置最低分辨率 2/4/8 MP、IR 距离（演示范围 0–500 米）和 PoE 条件。

2. IR 为空、负数、超出范围或非数字时将阻止结果和 CSV。选择 All/FAIL/UNVERIFIED 筛选，点击状态查看模拟依据，或重置。

3. 下载全部 CSV，无论当前筛选如何均导出 9 行。仅为模拟评估，不是合规认证或可提交客户的报告。

4. 进入 CCTV/PoE 计算器，选择 Retail 8、Office 16、Campus 64，或输入 1–256 台摄像头（整数）、0.1–100 Mbps、1–365 天（整数）、每台 0–100 W。

5. 查看带宽 Mbps、十进制存储 TB 和预留 25% 的 PoE 功率。Campus 64 台、6 Mbps、45 天、15 W 的示例为 384 Mbps、186.62 TB、1,200 W，均为估算。

6. 可通过 Fastwork 申请在线服务或查看 Payhip 工具。使用匿名反馈表或 GitHub Issues，请勿提供真实项目机密或个人资料。支持二维码为自愿，不付款亦可试用。

仅使用虚构数据。采购安装前应独立检查制造商资料，并由具备资质的工程师确认。自愿转账前请在银行应用核实收款人。

## हिन्दी — इंजीनियरिंग उपकरण

1. मुफ्त TOR तुलना खोलें। न्यूनतम रिज़ॉल्यूशन 2/4/8 MP, IR (डेमो सीमा 0–500 मीटर) और PoE आवश्यकता चुनें।

2. खाली, ऋणात्मक, सीमा से बाहर या गैर-संख्यात्मक IR होने पर परिणाम/CSV रुकेंगे। All/FAIL/UNVERIFIED फ़िल्टर चुनें, मॉडल स्थिति दबाकर काल्पनिक साक्ष्य देखें या रीसेट करें।

3. सभी मानदंड CSV डाउनलोड करें; फ़िल्टर से अलग सभी 9 पंक्तियाँ निर्यात होती हैं। यह केवल काल्पनिक मूल्यांकन है, अनुपालन प्रमाणपत्र नहीं।

4. CCTV/PoE कैलकुलेटर में Retail 8, Office 16 या Campus 64 चुनें, या कैमरे 1–256 (पूर्णांक), बिटरेट 0.1–100 Mbps, स्टोरेज 1–365 दिन (पूर्णांक) और प्रति कैमरा 0–100 W दर्ज करें।

5. बैंडविड्थ Mbps, दशमलव स्टोरेज TB और 25% अतिरिक्त PoE देखें। Campus 64, 6 Mbps, 45 दिन, 15 W उदाहरण: 384 Mbps, 186.62 TB, 1,200 W। ये अनुमान हैं।

6. Fastwork से ऑनलाइन सेवा अनुरोध करें या Payhip टूल देखें। गुमनाम फीडबैक फ़ॉर्म/GitHub Issues में निजी परियोजना या व्यक्तिगत जानकारी न दें। सहायता QR ऐच्छिक है; प्रयोग मुफ्त है।

केवल काल्पनिक डेटा उपयोग करें। खरीद/स्थापना से पहले निर्माता के डेटाशीट और योग्य इंजीनियर की स्वीकृति लें। स्वैच्छिक भुगतान से पहले बैंक ऐप में प्राप्तकर्ता सत्यापित करें।

## Feedback / ข้อเสนอแนะ

Anonymous form: https://docs.google.com/forms/d/e/1FAIpQLSclzSgcv4sac0lIoQgwZMb4F3C5l-E6Njus9-3kBd3a7n_hVg/viewform

GitHub: https://github.com/sanekramth-sys/specaxis-community/issues