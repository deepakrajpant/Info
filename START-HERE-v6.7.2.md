# Dream Japan v6.7.2 — consolidated website update (release candidate)

## Update गर्ने files
GitHub Pages मा पहिले staging/test repository (grid) मा **index.html, script.js, sw.js** replace गर्नुहोस्। Production (Info) तुरुन्त नबदल्नुहोस्। यो एउटै ZIP मा पूरा website code, Firebase rules/indexes र QA पनि छन्। Existing repository का photos, audio, icons, CNAME, guidebook वा अरू assets मेटाउनु हुँदैन; ठूलो media files यो ZIP मा फेरि समावेश गरिएका छैनन्।

- v6.7.0 सँग तुलना गर्दा Firebase rules र indexes पहिलेका जस्तै छन्। v6.7.0 का rules/indexes live मा लागू नभएका भए isolated test project/emulator मा मिलाएर मात्र publish गर्नुहोस्; existing indexes नहटाउनुहोस्।
- ZIP वा GitHub मा rules file राख्दैमा live Firebase rules बदलिँदैनन्।
- **Live production, data, permissions र billing यो काममा छोइएको छैन।**

## सुधार
1. Admin login → सीधै Overview; Student agreement, reviews, notification का अनावश्यक reads/loops हटाइएका छन्।
2. Overview र Requests खोल्दा cached snapshot मात्रै, initial empty cache हुँदा पनि automatic refresh हुँदैन। Refresh Data मात्र नयाँ data पढ्छ। Latest requests 5, Load more स्पष्ट action बाट अर्को 10; Approve/Reject पछि स्थानीय cache सच्याइन्छ। Overview को संख्या Refresh Data सम्म पुरानै हो, timestamp देखिन्छ। Online Students count Overview मा manual; अलग online view को 10 min default check कायम।
3. विद्यार्थी content cache: नभए read → saved time सहित cache; उही version भए 6 hours पछि पनि bulk data read नगर्ने। appConfig/main को एक version listener, असफल भए 6-hour default check fallback। Version बदलिए सम्बन्धित data refresh; चलिरहेको exam/practice बीचमा data नफेर्ने।
4. Random Mock/Section Practice (allQuestions), Oct–Nov र Dec–Jan compact question packs — Free/Premium अलग। Firestore quota/permission/network error हुँदा अनावश्यक fallback fan-out रोकिएको। पुराना sets हटाइएका छैनन्; वास्तविक access/expiry जाँच सुरक्षित रहन्छ।
5. Admin → Settings → Mock Test Settings → Update All Sets: bounded question packs तथा public catalog metadata, plans, approved public experiences, global public notifications को compact summary तयार गर्छ। appConfig/main मा सुरक्षित public display fields र version राखिन्छ; पुराना source collections fallback कायम। Targeted/private notifications, admin logs, student details, private feedback, entitlement, leaderboard परिणाम र canonical set identity/number reservations छुट्टै। सार्वजनिक set metadata मा प्रकाशित ID/number मात्र, unpublished प्रश्न/उत्तर राखिँदैन। Firestore document आकारलाई सुरक्षित सीमा।
6. Admin → Settings → Mock Test Settings → Test visibility: Random, AI, section practice, official/past groups तथा हरेक Previous Google Form set Hide/Show। देखिने Google Forms को क्रम 1…N; खाली imported test message हटाइएको। Existing URL र ID बदलिएको छैन; Google Form स्वयं बन्द हुँदैन।
7. Read, Write & Cache Control: meaningful time settings + Save, Version Update; Overview/Requests manual-only। पुराना payment, result, security, student profile र install functionality जोगाइएको छ।

## प्रयोग सुरु गर्नु अघि
1. वर्तमान GitHub commit, Firebase rules र data को सुरक्षित backup राख्नुहोस्।
2. पहिले isolated staging (सम्भव भए छुट्टै Firebase project वा emulator) मा rules/login, Free/Premium/expired/blocked/admin, exam start/resume/result, payment, notification, Form links जाँच्नुहोस्। grid र Info दुवैले मूल project प्रयोग गरेमा quota साझा हुन्छ।
3. 6.7.0 का rules/indexes Firebase मा लागू गर्ने भए emulator मा वास्तविक authorization test गरेर सुरक्षित क्रम अपनाउनुहोस्। नयाँ rules ले कुनै छात्रको निजी data अरूलाई खुल्नु हुँदैन। 
4. आवश्यक rules/indexes र website staging सफल भएपछि मात्र, quota पर्याप्त र विद्यार्थी कम भएको बेला **Update All Sets** एकपटक चलाउनुहोस्। Source data पढेर derived summaries बनाउने कामले पहिलो पटक reads/writes खर्च गर्छ। सबै source set, history र users यथावत् रहन्छन्। गरिसकेपछि cold र warm cache बाट अभ्यास जाँच्नुहोस्।
5. Firebase Usage / Query Insights मा reads तुलना गर्नुहोस् (Data tab बारम्बार खोलेर थप reads नगर्नुहोस्)। अन्तिम browser/mobile test सफल भएपछि मात्र production replace गर्नुहोस्।

## Verification
११ स्थानीय Node regression suites, script/service-worker syntax र JSON parsing पास। QA/latest-test-log.txt हेर्नुहोस्। यो स्थानीय mocked/test code हो, actual Firebase billing, emulator rule evaluator, deployed auth वा real mobile speed नापिएको छैन। त्यो staging मा प्रमाणित गर्न बाँकी छ। वास्तविक reads घट्ने प्रतिशत guarantee गरिएको छैन।

Rollback: पुरानो code commit र rules backup restore गर्नुहोस्; नयाँ derived docs तुरुन्त delete गर्नु पर्दैन।
