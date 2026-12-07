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
- 2026-12-07: mockstudyhub.com अब खुलती है (Firebase Hosting, Flutter CanvasKit)। पर gstatic.com/razorpay network में ब्लॉक हैं, इसलिए Lighthouse स्कोर नहीं निकला। मुख्य समस्याएँ: भारी JS + CanvasKit, 2.2 MB के PNG logo, Razorpay script दो बार लोड होता है, robots/sitemap नहीं हैं।
