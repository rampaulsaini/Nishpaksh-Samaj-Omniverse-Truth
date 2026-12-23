# सात AI Agent / Coding-Agent GitHub repositories — संदर्भ सूची

**तैयारी की तारीख:** 2026-12-23  
**स्थिति:** शोध-शाखा में संदर्भ-संग्रह; कोई repository clone, install, execute या integrate नहीं की गई।  
**उद्देश्य:** उपयोगकर्ता द्वारा बताए सात repository-विषयों के लिए संभावित GitHub स्रोतों को एक जगह सुरक्षित रखना। जहाँ वर्णन से एक से अधिक repo संभव थे, वहाँ चयन को संभावित मिलान कहा गया है।

## सात repositories

| क्रम | उपयोगकर्ता का विषय | संभावित GitHub repository | उद्देश्य / पहचान | सावधानी |
|---:|---|---|---|---|
| 1 | Browser use — वास्तविक browser में pages खोलना, click करना, forms भरना | https://github.com/browser-use/browser-harness | Browser Harness, Chrome DevTools Protocol के जरिए coding agents को वास्तविक Chrome session से जोड़ने का विकल्प बताता है। | वास्तविक browser access में logged-in sessions और संवेदनशील खातों का जोखिम है। प्रत्येक action पर स्पष्ट अनुमति, least privilege और review जरूरी। |
| 2 | Persistent agent memory | https://github.com/rohitg00/agentmemory | AI coding agents के लिए persistent memory का दावा करने वाला project। | “हर task में सीखना” repository का स्वतः सत्यापित परिणाम नहीं; retention, privacy, deletion, cross-project isolation और failure modes की जाँच जरूरी। |
| 3 | Scientific Agent Skills — 160+ research skills | https://github.com/K-Dense-AI/scientific-agent-skills | Scientific Agent Skills का सार्वजनिक संग्रह; संबंधित शोध-पत्र 163 procedural skills और 16 क्षेत्रों का वर्णन करता है। | Skills वैज्ञानिक निर्णय का विकल्प नहीं; प्रत्येक method, source, data provenance और निष्कर्ष की मानव समीक्षा जरूरी। |
| 4 | Diagram Design — साफ़ editorial diagrams | https://github.com/cathrynlavery/diagram-design | Claude Code, Codex आदि के लिए 54 प्रकार के editorial diagrams; HTML/SVG output और charts/workflows सहित। | README और skill विवरण उपयोगकर्ता के “clean diagrams / plot code workflows” वर्णन से मेल खाते हैं। |
| 5 | Anthropic Cybersecurity Skills | https://github.com/mukul975/Anthropic-Cybersecurity-Skills | AI agents के लिए cybersecurity skill collection। | यह community-created project है; Anthropic PBC का आधिकारिक उत्पाद/समर्थन नहीं माना जाए। Dual-use सामग्री केवल अपने या लिखित अनुमति वाले systems पर। |
| 6 | Awesome Harness Engineering — orchestration patterns | https://github.com/ai-boost/awesome-harness-engineering | Agent harness, orchestration, evaluations, memory, MCP, permissions और observability पर curated सूची। | “Awesome” सूची में शामिल होना किसी tool की सुरक्षा, गुणवत्ता या production readiness का प्रमाण नहीं। |
| 7 | OpenViking — agent context | https://github.com/volcengine/OpenViking | Agents के लिए context database; memory, knowledge/RAG और skills को एक filesystem-जैसे ढाँचे में व्यवस्थित करने का project। | License AGPL-3.0 दिखाई गई; SRI में उपयोग से पहले license obligations, deployment model, data handling और security review जरूरी। |

## स्रोत से मिली पहचान की पुष्टि

- Browser Harness README इसे real Chrome से coding agents जोड़ने वाला project बताता है; Browser Use का मौजूदा CLI/engine संबंध भी README में वर्णित है।
- Agent Memory repository का वर्णन persistent memory for AI coding agents है।
- Scientific Agent Skills के शोध-पत्र में 163 skills / 16 practice areas का उल्लेख है; इसलिए “160+” वर्णन इससे मेल खाता है।
- Diagram Design का संभावित repository नाम और लेखक खोज परिणाम में मिला; उपयोगकर्ता का संक्षिप्त विवरण अकेले exact identification की गारंटी नहीं देता।
- Anthropic Cybersecurity Skills repository स्वयं community project होने की चेतावनी देती है; Anthropic से संबद्धता का दावा नहीं करना चाहिए।
- Awesome Harness Engineering सूची में orchestration, memory, MCP, permissions और observability जैसे विषय शामिल हैं।
- OpenViking स्वयं को agents के लिए context database बताता है और README में AGPL-3.0 license दिखाता है।

## SRI के लिए प्रारंभिक समीक्षा-क्रम — अभी कोई स्थापना नहीं

1. पहले केवल README, LICENSE, SECURITY policy, release history और open issues पढ़ें।
2. किसी भी repo को production credentials, personal browser profile या customer data न दें।
3. Browser automation को पहले isolated test account और non-production website पर जाँचें।
4. Memory tool में data retention, export, deletion, cross-project leakage और prompt-injection जोखिम जाँचें।
5. Scientific skills के लिए source citations, reproducibility, uncertainty और human review अनिवार्य रखें।
6. Cybersecurity skills को केवल defensive review और स्पष्ट रूप से authorized lab तक सीमित रखें।
7. प्रत्येक candidate के लिए version pin, dependency/SBOM review, license check, reproducible test और rollback plan बनाएँ।

## सीमा और अगला सत्यापन

यह सूची सात संभावित repositories के links को सुरक्षित करती है; यह security audit, license approval, installation approval या SRI integration नहीं है। क्रम 4 का मिलान repository README से पुष्ट हुआ। क्रम 2 और 6 उपयोगकर्ता के मूल वीडियो/पोस्ट के प्रत्यक्ष URL के बिना सबसे संभावित चयन हैं; मूल पोस्ट मिलने पर नामों की अंतिम पुष्टि की जा सकती है। यदि मूल वीडियो या पोस्ट का URL मिले तो repository identity को उसके साथ cross-check किया जा सकता है।

**किसी भी repository को SRI के किसी project में install, copy, fork, grant access या integrate नहीं किया गया है।**
