# my-jarvis 🤖

Rishabh का निजी AI सहायक, जो Claude Code पर चलता है। पूरा काम मोबाइल से होता है।

## Jarvis को कैसे चलाएँ

**तरीका 1: चैट से (आसान)**
1. Claude ऐप में **Code** टैब खोलें।
2. रिपो `-my-jarvis` चुनें।
3. हिंदी में लिखें, जैसे:
   - "Jarvis, आज के टास्क करो"
   - "Jarvis, mockstudyhub के लिए 3 नए फ़ीचर आइडिया रिसर्च करो"

**तरीका 2: एक टैप से (Routine)**
1. `claude.ai/code/routines` खोलें।
2. एक routine में रिपो `-my-jarvis` और यह प्रॉम्प्ट डालें: `Jarvis, CLAUDE.md के हिसाब से tasks/todo.md का अगला टास्क करो।`
3. शेड्यूल न लगाएँ। जब चाहें, **Run now** दबाएँ। Pro प्लान में दिन में 5 बार तक चल सकता है।

## नया टास्क कैसे जोड़ें
GitHub ऐप या वेबसाइट में `tasks/todo.md` खोलें और `## करने हैं` में एक लाइन जोड़ें:
```
- [ ] टास्क का विवरण
```
या चैट में Jarvis से कहें: "यह टास्क todo में जोड़ दो"।

## फ़ाइलें
| फ़ाइल | काम |
|---|---|
| `CLAUDE.md` | Jarvis का व्यक्तित्व, काम का क्रम और नियम |
| `.claude/agents/coder.md` | कोड लिखने वाला सब-एजेंट |
| `.claude/agents/reviewer.md` | जाँच करने वाला सब-एजेंट |
| `.claude/agents/researcher.md` | रिसर्च करने वाला सब-एजेंट |
| `memory/notes.md` | Jarvis की याददाश्त |
| `tasks/todo.md` | टास्क लिस्ट |
| `reports/` | हर रन की रिपोर्ट |
