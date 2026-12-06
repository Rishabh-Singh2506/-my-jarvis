# Jarvis की याददाश्त

> Jarvis हर रन के बाद यहाँ ज़रूरी बातें जोड़ेगा। इसे छोटा और साफ़ रखना है।

## Rishabh के बारे में
- मोबाइल से काम करते हैं, कंप्यूटर नहीं है।
- Claude Pro प्लान है।
- हिंदी में बात करना पसंद है। छोटे और सीधे जवाब चाहिए।

## प्रोजेक्ट
- **mockstudyhub.com**: AI मॉक टेस्ट जनरेटर (Flutter/Dart)
- **WhatsApp Web एक्सटेंशन (आइडिया)**: ऑफ़िस ग्रुप के मैसेज भेजने वाले के हिसाब से दिखाना
- **दुकानदार कैटलॉग (आइडिया)**: दुकानदार अपने प्रोडक्ट दिखा सकें

## फ़ैसले
- 2026-12-06: Jarvis बनाया गया। यह तभी चलता है जब Rishabh बुलाते हैं, कोई तय समय नहीं है।
- 2026-12-06: mockstudyhub.com review रुका है। Network में साइट allow नहीं है और web-fetch पर DNS error आया। Rishabh से domain/repo पूछा है।
- 2026-12-06: Lighthouse जाँच भी रुकी: proxy 403/502, PageSpeed API quota 429। Network allow ज़रूरी।
- 2026-12-06: साइट अब खुलती है। Flutter web, canvaskit, main.dart.js 3.3MB, favicon 759KB, Razorpay script दो बार। Lighthouse CLI की permission नहीं मिली।
