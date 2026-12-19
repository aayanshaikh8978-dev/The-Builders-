THE BUILDERS — Android Project (Prototype 0.8)

लक्ष्य: Android गेम का अंतिम डाउनलोड/इंस्टॉल साइज़ अधिकतम 1 GB के अंदर रखना।

यह Android प्रोजेक्ट है, तैयार APK नहीं। इसमें गेम का HTML प्रोटोटाइप Android WebView में खुलता है।

कंप्यूटर के बिना मोबाइल से APK बनाने का तरीका (GitHub Actions cloud build):
1. GitHub पर अपना अकाउंट बनाएं/साइन इन करें।
2. नया repository बनाएं और इस ZIP के अंदर का पूरा प्रोजेक्ट अपलोड करें।
3. Repository में Actions टैब खोलें।
4. “Build THE BUILDERS APK” workflow चुनें और “Run workflow” दबाएं।
5. Build सफल होने पर workflow run के नीचे Artifacts में THE-BUILDERS-debug-APK मिलेगा। उसे डाउनलोड करके ZIP खोलें और APK फोन में इंस्टॉल करें।

ध्यान दें:
- यह debug APK होगा, Play Store release के लिए signed release build अलग से चाहिए।
- 1 GB अधिकतम लक्ष्य है; APK को जबरदस्ती 1 GB का नहीं बनाया जाएगा। वास्तविक आकार build के बाद पता चलेगा।
- अभी का प्रोटोटाइप छोटा है; बड़े 3D assets जुड़ने पर आकार बढ़ेगा।
- Three.js CDN से लोड होता है; पहली बार 3D लाइब्रेरी लाने के लिए इंटरनेट चाहिए।
- Android फोन पर क्रैश, कंट्रोल, ग्राफिक्स और परफॉर्मेंस टेस्ट अभी बाकी हैं।
- यह Prototype 0.8 है, पूरा तैयार/शिप किया हुआ गेम नहीं।
