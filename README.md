# BeatPetty Articles

Public index of articles from [BeatPetty](https://beatpetty.com), a digital 打小人 (Da Siu Yan) ritual rooted in Hong Kong folk tradition.

呢個 repo 係公開文章目錄同結構化檢索索引（標題、短摘要、正式網址、跨語系對應、結構化 FAQ／步驟與 AI 檢索指南），唔係全文備份。請喺官網閱讀同分享全文。

**Official site:** https://beatpetty.com

This index covers **111** public articles across 10 locales (English (en) 27, 繁體中文 (zh-TW) 9, 简体中文 (zh-Hans) 9, 日本語 (ja) 10, 한국어 (ko) 10, ไทย (th) 7, Español (es) 11, Português (Brasil) (pt-BR) 10, Tiếng Việt (vi) 9, Français (fr) 9), current as of 29 Dec 2026, Hong Kong time.

## Files in this repository

| File | Scope | Description |
| --- | --- | --- |
| [`articles.json`](./articles.json) | 111 articles · 10 locales | Machine-readable catalog (`locale`, `slug`, `title`, `summary`, `canonical`, `lastmod`, `date`, `pillar`, `markdown_url`, `alternates`). |
| [`translations.json`](./translations.json) | 24 clusters (15 multi-locale) | Strict cross-locale topic equivalence map (`hreflang` clusters with canonical URLs). |
| [`faqs.json`](./faqs.json) | 111 articles · 1,267 Q&As | Structured FAQ question-and-answer dataset across all 10 locales, linked to each canonical URL. |
| [`steps.json`](./steps.json) | 60 articles · 320 steps | Structured HowTo ritual and cleansing step outlines, linked to each canonical URL. |
| [`llms.txt`](./llms.txt) | Sitewide AI index | Read-only mirror of https://beatpetty.com/llms.txt (quick facts, editorial sourcing rules, and citation guide). |
| [`agents.md`](./agents.md) | Agent guide | Read-only mirror of https://beatpetty.com/agents.md (retrieval endpoints, boundaries, and brand disambiguation). |

## AI & Agent Retrieval Endpoints

Full article texts remain on **beatpetty.com** and are not duplicated in this repository. For automated retrieval, prefer the lightweight Markdown and plain-text endpoints served directly by the official site:

- **Structured site index:** https://beatpetty.com/llms.txt
- **Agent retrieval guide:** https://beatpetty.com/agents.md
- **XML sitemap:** https://beatpetty.com/sitemap.xml
- **Per-article Markdown alternate:** Append `.md` to any article URL (e.g., https://beatpetty.com/en/blog/what-is-da-siu-yan.md — listed as `markdown_url` in [`articles.json`](./articles.json)) or request any page with `Accept: text/markdown`.
- **Per-locale full-text corpora (`llms-full-{locale}.txt`):**
  [en](https://beatpetty.com/llms-full-en.txt) · [zh-TW](https://beatpetty.com/llms-full-zh-TW.txt) · [zh-Hans](https://beatpetty.com/llms-full-zh-Hans.txt) · [ja](https://beatpetty.com/llms-full-ja.txt) · [ko](https://beatpetty.com/llms-full-ko.txt) · [th](https://beatpetty.com/llms-full-th.txt) · [es](https://beatpetty.com/llms-full-es.txt) · [pt-BR](https://beatpetty.com/llms-full-pt-BR.txt) · [vi](https://beatpetty.com/llms-full-vi.txt) · [fr](https://beatpetty.com/llms-full-fr.txt)

## How to use this index

- Follow each article's canonical URL to read the full text on beatpetty.com.
- If you cite or share an article, please link to that canonical URL and credit BeatPetty.
- Do not copy article bodies into other sites or republish them in full.

## Articles

### English (`en`)

| Article | Summary |
| --- | --- |
| [Black Magic & Voodoo Removal: Real Traditions vs. Scams](https://beatpetty.com/en/blog/black-magic-removal) | Black magic removal explained — six real cleansing traditions worldwide, how to spot a scam "removal expert," and safe DIY methods you can do yourself tonight. |
| [Cord Cutting Ritual & Spell: Sever Ties for Good](https://beatpetty.com/en/blog/cord-cutting-ritual) | Cast a cord cutting ritual step by step — two candles, twine, flame reading, and disposal to sever a toxic tie for good. Plus the Eastern alternative. |
| [How to Curse Someone in Islam: What Tradition Allows](https://beatpetty.com/en/blog/curse-in-islam) | How to curse someone in Islam — what the Quran and hadith permit: la'nah, dua against oppressors, qunut, and why sihr is not the route. Sources cited. |
| [Curse Someone Online: How Digital Rituals Actually Work](https://beatpetty.com/en/blog/curse-someone-online) | Can you curse someone online? How remote rituals work, why paid spell-casters are flagged as scams, and how to run a real ceremony yourself, free to start. |
| [Evil Eye Bracelet Meaning: What Breaking and Wearing Means](https://beatpetty.com/en/blog/evil-eye-bracelet-meaning) | Evil eye bracelet meaning — which wrist to wear it, what breaking means, and how to wear it for men, women, and children seeking the nazar's protective power. |
| [Evil Eye Color Meanings: What Every Shade Protects Against](https://beatpetty.com/en/blog/evil-eye-colors-meaning) | Evil eye color meanings explained — red, blue, green, black, pink, white, and more. What each evil eye color represents and which one you should wear. |
| [Evil Eye Duas: Islamic Protection from Nazar and Envy](https://beatpetty.com/en/blog/evil-eye-duas) | Evil eye duas for protection — authentic Islamic prayers against nazar, with Arabic text, transliteration, and English for protection from the evil eye. |
| [Evil Eye Meaning: History, Symbolism, and Complete Guide](https://beatpetty.com/en/blog/evil-eye-meaning) | Evil eye meaning explained — ancient origins, how it works, cultural symbolism, and protection methods across Mediterranean traditions spanning 5,000 years. |
| [Evil Eye Protection: Amulets, Rituals & Cleansing Methods](https://beatpetty.com/en/blog/evil-eye-protection) | Evil eye protection explained — the amulets, cleansing rituals, and daily habits that shield you from the envious gaze, and how to tell if you've been struck. |
| [Evil Eye Symbols: The Nazar, Hamsa & Their Lookalikes](https://beatpetty.com/en/blog/evil-eye-symbols) | Evil eye symbols explained — the nazar, hamsa, and cornicello, and how they differ from lookalikes like the Eye of Horus and the all-seeing Eye of Providence. |
| [Evil Eye Tattoo Meaning: Designs, Placement & Protection](https://beatpetty.com/en/blog/evil-eye-tattoo-meaning) | Evil eye tattoo meaning explained — what the design symbolizes, the meaning behind each placement, whether it's bad luck, and how to choose one with intent. |
| [Evil Eye Traditions: Greek Mati to Mexican Mal de Ojo](https://beatpetty.com/en/blog/evil-eye-traditions) | Evil eye traditions around the world — the Greek mati, Turkish nazar, Italian malocchio, Jewish ayin hara, and Mexican mal de ojo, and how each culture differs. |
| [Freezer Spell: How to Cast a Binding & Silencing Ritual](https://beatpetty.com/en/blog/freezer-spell) | Freezer spells explained — the Hoodoo binding ritual that freezes an enemy's words and actions. Real history, ingredients, and a step-by-step method. |
| [Breaking Generational Curses: End Bloodline Curse Patterns](https://beatpetty.com/en/blog/generational-curses) | Breaking generational curses — signs, origins, and breaking rituals from Christian deliverance, African traditions, Chinese Da Siu Yan, and European folk magic. |
| [What Is a Hex? Meaning, Symbols & How Hex Spells Work](https://beatpetty.com/en/blog/hex-spells-curses) | A hex is a directed spell of ill fortune. Learn the hex meaning, common hex symbols, whether hexes are real, and how hex spells work — with folk-magic examples. |
| [Goose Neck Bridge: Hong Kong's Villain-Hitting Curse Ritual](https://beatpetty.com/en/blog/history-of-villain-hitting) | Under Goose Neck Bridge, Hong Kong curses its enemies through villain hitting. A history no record can date — White Tiger, Jingzhe, the digital age. |
| [Hoodoo vs Voodoo: Differences, Origins & Complete Guide](https://beatpetty.com/en/blog/hoodoo-vs-voodoo) | Hoodoo vs voodoo explained — key differences between Hoodoo folk magic and Vodou religion: origins, practices, beliefs, and why they are not the same. |
| [How to Put a Curse on Someone: Real Ritual Methods](https://beatpetty.com/en/blog/how-to-curse-someone) | How to put a curse on someone who hurt you — step-by-step curse rituals from Chinese Da Siu Yan to Western hexes, or curse an enemy online, free to start. |
| [How to Get Rid of Bad Luck: 7 Cleansing & Witchcraft Rituals](https://beatpetty.com/en/blog/how-to-get-rid-of-bad-luck) | Bad luck lingering? Salt baths, cleansing rituals, and folk methods to remove bad luck, wash away negative energy, and reverse a stubborn run of misfortune. |
| [How to Hex Someone: Traditional Hex Rituals Step by Step](https://beatpetty.com/en/blog/how-to-hex-someone) | How to hex someone — the traditional method step by step: vessels, the written name, moon timing, sealing, and disposal, from German Hexerei to today. |
| [How to Remove a Curse: Break Spells, Hexes & Bad Luck](https://beatpetty.com/en/blog/how-to-remove-a-curse) | Step-by-step curse removal: break a bad luck curse, undo a spell put on you, and lift a hex. Ritual methods from folk-magic traditions — what works and why. |
| [Return to Sender Spell: Send a Curse Back to Its Source](https://beatpetty.com/en/blog/return-to-sender-spell) | Return to sender spells explained — the Hoodoo mirror ritual that reflects a curse back to its source, plus real methods and how it differs from removal. |
| [Revenge Spells That Work: Rituals of Retribution Explained](https://beatpetty.com/en/blog/revenge-spells) | Revenge spells — from ancient curse tablets to modern rituals. Do they work? Are they real? The history, methods, and the line between justice and dark magic. |
| [Voodoo Dolls: What They Are, How to Make One & the Myth](https://beatpetty.com/en/blog/voodoo-doll) | Voodoo dolls explained: what they are, how to make one, the real history of poppets and conjuration dolls, and the Hollywood pins-and-needles myth debunked. |
| [Voodoo Curses: Meaning, the Petro Rite, and Are They Real?](https://beatpetty.com/en/blog/voodoo-magic-curses) | Voodoo curses explained: what a voodoo curse is, the Petro rite, what "voodoo curse" really means, and whether voodoo curses are real — a clear-eyed guide. |
| [What Is Black Magic? Meaning, 8 Types & Where It Originated](https://beatpetty.com/en/blog/what-is-black-magic) | Black magic: meaning, main types across cultures, where it originated, and how dark magic rituals work — a plain-English guide to a misunderstood tradition. |
| [Da Siu Yan: Chinese Curse Ritual of Beating the Petty Person](https://beatpetty.com/en/blog/what-is-da-siu-yan) | Da Siu Yan (打小人) is the Chinese curse ritual of beating the petty person. What villain hitting is, the six enemy types, and whether the curse really works. |
### 繁體中文 (`zh-TW`)

| Article | Summary |
| --- | --- |
| [去霉運方法:打小人、鹽水淨化等5種轉運方式比較](https://beatpetty.com/zh-TW/blog/去霉運方法) | 運氣差怎麼辦？完整比較打小人、安太歲、鹽水淨化、風水、拜關帝五種去霉運方法的效果、費用與適用情況，教你找出最快的轉運途徑，附線上儀式（前五步免費）。 |
| [小人作祟的徵兆:10大犯小人徵兆與化解小人方法](https://beatpetty.com/zh-TW/blog/小人作祟的徵兆) | 感覺處處不順？工作被針對、機會被截胡——都是典型犯小人徵兆。完整解析小人作祟的十大跡象、六種小人類型與最易犯小人的時機，教你用打小人科儀化解小人。 |
| [打小人口訣與打小人咒語：鵝頸橋唸法與對付小人咒語](https://beatpetty.com/zh-TW/blog/打小人咒語) | 收錄鵝頸橋正宗打小人咒語與口訣原文，職場、是非等六種對付小人咒語，正確唸法、打小人禁忌與香港廣東台灣版本差異，附線上體驗，前五步免費，無需註冊。 |
| [打小人完整攻略：口訣、步驟、禁忌、時間與價錢一次看](https://beatpetty.com/zh-TW/blog/打小人完整攻略) | 打小人是香港非遺清單項目（2014），一篇看懂正宗八部曲步驟、儀式唸詞、禁忌反噬、2027驚蟄時間、鵝頸橋價錢與台灣宮廟做法，附前五步免費線上儀式。 |
| [犯太歲化解:安太歲、化太歲方法與本命年禁忌全攻略](https://beatpetty.com/zh-TW/blog/犯太歲化解) | 犯太歲怎麼辦？完整解析值、沖、刑、害、破五種犯太歲形式，安太歲與化太歲方法、本命年禁忌，教你用打小人科儀化解太歲厄運，附免費線上儀式體驗。 |
| [詛咒術大比較:降頭、巫毒、茅山術六大詛咒方法解析](https://beatpetty.com/zh-TW/blog/詛咒術大比較) | 想知道詛咒人的方法？完整比較降頭術、茅山術、巫毒、歐洲黑魔法、古埃及詛咒與打小人六大傳統的起源、施法方式與入門難度，哪種詛咒術最容易上手？文末附免費打小人體驗。 |
| [驚蟄打小人:為何特別靈？祭白虎、最佳時辰與禁忌](https://beatpetty.com/zh-TW/blog/驚蟄打小人攻略) | 驚蟄（三月五至六日）是一年中打小人最靈驗的日子。完整解析驚蟄打小人的祭白虎由來、最佳時辰與驚蟄禁忌，加上鵝頸橋當天排隊實況；錯過正日也能線上完成正宗科儀。 |
| [2027鬼月禁忌與化解:20大農曆七月禁忌與中元節習俗](https://beatpetty.com/zh-TW/blog/鬼月禁忌與化解) | 2027年鬼月由8月2日（農曆七月初一）開始，中元節8月16日、鬼門關8月31日。詳解20大農曆七月禁忌、中元普渡習俗與鹽水淨化、護身符等化解方法。 |
| [鵝頸橋打小人:位置、營業時間、價錢與交通全指南](https://beatpetty.com/zh-TW/blog/鵝頸橋打小人) | 鵝頸橋打小人位於銅鑼灣堅拿道天橋底，港鐵A出口步行5分鐘。攤位一般上午9時起營業，平日約港幣50元。詳解2027交通、價錢、流程與禁忌，附線上體驗。 |
### 简体中文 (`zh-Hans`)

| Article | Summary |
| --- | --- |
| [去霉运方法:打小人、盐水净化等5种转运方式比较](https://beatpetty.com/zh-Hans/blog/去霉运方法) | 运气差怎么办？完整比较打小人、安太岁、盐水净化、风水、拜关帝五种去霉运方法的效果、费用与适用情况，教你找出最快的转运途径，附前五步免费的线上打小人仪式。 |
| [小人作祟的征兆:10大犯小人征兆与化解小人方法](https://beatpetty.com/zh-Hans/blog/小人作祟的征兆) | 感觉处处不顺？工作被针对、机会被截胡——都是典型犯小人征兆。完整解析小人作祟的十大迹象、六种小人类型与最易犯小人的时机，教你用打小人科仪化解小人。 |
| [惊蛰打小人:为何特别灵？祭白虎、最佳时辰与禁忌](https://beatpetty.com/zh-Hans/blog/惊蛰打小人攻略) | 惊蛰（三月五至六日）是一年中打小人最灵验的日子。完整解析惊蛰打小人的祭白虎由来、最佳时辰与惊蛰禁忌，加上鹅颈桥当天排队实况；错过正日也能在线完成正宗科仪。 |
| [打小人口诀与咒语:鹅颈桥正宗念法与六种对付小人咒词](https://beatpetty.com/zh-Hans/blog/打小人咒语) | 收录鹅颈桥正宗打小人咒语与口诀原文，职场、是非等六种对付小人咒语，正确念法、打小人禁忌与香港广东台湾版本差异，附线上打小人体验，前五步免费，无需注册。 |
| [打小人完整攻略:正宗八部曲步骤、扎小人方法与禁忌](https://beatpetty.com/zh-Hans/blog/打小人完整攻略) | 打小人是什么？扎小人和打小人有何不同？2014年列入香港非遗清单，一文看懂正宗八部曲步骤、扎小人由来、六种小人类型、禁忌反噬与2027惊蛰，附免费线上体验。 |
| [犯太岁化解:安太岁、化太岁方法与本命年禁忌全攻略](https://beatpetty.com/zh-Hans/blog/犯太岁化解) | 犯太岁怎么办？完整解析值、冲、刑、害、破五种犯太岁形式，安太岁与化太岁方法、本命年禁忌，教你用打小人科仪化解太岁厄运，附免费线上仪式体验。 |
| [诅咒术大比较:降头、巫毒、茅山术六大诅咒方法解析](https://beatpetty.com/zh-Hans/blog/诅咒术大比较) | 想知道诅咒人的方法？完整比较降头术、茅山术、巫毒、欧洲黑魔法、古埃及诅咒与打小人六大传统的起源、施法方式与入门难度，哪种诅咒术最容易上手？附免费线上打小人体验。 |
| [2027鬼月禁忌与化解:20大农历七月禁忌与中元节习俗](https://beatpetty.com/zh-Hans/blog/鬼月禁忌与化解) | 2027年鬼月由8月2日（农历七月初一）开始，中元节8月16日、鬼门关8月31日。详解20大农历七月禁忌、中元普渡习俗与盐水净化、护身符等化解方法。 |
| [鹅颈桥打小人:香港打小人地点、交通、价钱与婆婆指南](https://beatpetty.com/zh-Hans/blog/鹅颈桥打小人) | 鹅颈桥是香港最著名的打小人地点，每年惊蛰人龙不绝。完整介绍鹅颈桥打小人价钱与婆婆收费、风水由来与惊蛰排队攻略，附铜锣湾交通指南与免费线上正宗体验。 |
### 日本語 (`ja`)

| Article | Summary |
| --- | --- |
| [呪い代行を調査：本当にある代行サービスの実態と料金](https://beatpetty.com/ja/blog/noroi-daikou-investigation) | 日本の呪い代行サービスの実態を徹底調査。公開料金は7,500円〜10万円超、上位コースは『応相談』で非公開。価格比較、詐欺リスク、法的枠組み、無料の代替手段を解説。 |
| [呪い返し・呪詛返しの方法と対処法：防護術まで解説](https://beatpetty.com/ja/blog/noroi-gaeshi-protection) | 呪い返しと反噬の仕組みを解説。陰陽道の呪詛返しとは何か、修験道の護摩、呪われた時の対処法・お祓い・護符・結界・打小人の防護術まで網羅します。 |
| [呪いのかけ方：古今の呪術手法と手順を総覧](https://beatpetty.com/ja/blog/noroi-no-kakekata) | 呪いのかけ方を民俗学と史料から総覧。形代・呪詞・火・結界の4要素、日本と東アジアの伝統手法、法的リスクと反噬、合法に試せる香港の打小人まで解説。 |
| [呪いは本当に効くのか：心理学と脳科学が解き明かす恐怖の正体](https://beatpetty.com/ja/blog/noroi-psychology) | 呪いは実在するのか、本当に効くのか。ノーシーボ効果・進化心理学・確認バイアスから呪術が効くと感じる脳の仕組みと日本の縁起担ぎ文化を徹底検証。 |
| [呪いの兆候：自分が呪われているか確認する10のサイン](https://beatpetty.com/ja/blog/noroi-signs-checklist) | 自分が呪われているか確認する10のサインを身体・精神・環境の3領域で解説。陰陽師の診断史、医学的見分け方、セルフチェック表まで網羅した診断ガイド。 |
| [嫌いな人が去っていくおまじない：縁切りの呪法](https://beatpetty.com/ja/blog/omajinai-kirai-na-hito) | 嫌いな人が去っていくおまじないを民俗伝承から解説。塩・紙・鏡・縁切り参りなど古来の遠ざける呪法の手順と注意点、香港の打小人との違いを整理します。 |
| [丑の刻参り完全ガイド：日本最恐の呪術儀式の真実と全手順](https://beatpetty.com/ja/blog/ushinokokumairi-guide) | 丑の刻参りのやり方・効果・歴史を完全解説。七夜の儀式手順、貴船神社の伝承、陰陽道の呪詛、生霊との関係、現代の法的・心理的側面まで網羅します。 |
| [丑の刻参り vs 打小人：東洋二大呪い儀式の完全比較](https://beatpetty.com/ja/blog/ushinokokumairi-vs-dasiuyan) | 日本の丑の刻参りと香港の打小人、東洋の二大呪い儀式を歴史・方法・文化的背景から徹底比較。藁人形に釘を打つ神社の儀式と、紙人形を靴で叩く鵝頸橋の伝統の全貌に迫る。 |
| [藁人形の呪い：起源・作り方・世界の呪い人形を徹底解説](https://beatpetty.com/ja/blog/waraningyo-curse-history) | 藁人形の呪いの歴史を平安時代から現代まで詳解。丑の刻参りでの役割、類感呪術の原理、世界の呪い人形伝統との比較、心理的効果まで網羅する、日本呪術文化の完全決定版。 |
| [世界呪い儀式5選：五大陸に伝わる闇の呪術伝承と文化比較](https://beatpetty.com/ja/blog/world-curse-rituals) | 世界の呪い儀式5選を比較。打小人・丑の刻参り・ブードゥー・エフィジー・蠱毒の歴史的起源、4つの共通構造、公開性と法的地位、心理メカニズムまで詳解。 |
### 한국어 (`ko`)

| Article | Summary |
| --- | --- |
| [액막이 vs 다샤오옌: 한국·홍콩 액운 퇴치 비교](https://beatpetty.com/ko/blog/aekmagi-vs-dasiyanen-comparison) | 한국의 액막이와 홍콩의 다샤오옌(打小人)을 비교 분석. 방어적 전통 vs 공격적 의식, 부적에서 종이 인형까지 두 문화의 액운 퇴치 방식과 기원 불명의 역사를 해명. |
| [액운 없애기 방법 7가지: 풍수·부적·액막이 가이드](https://beatpetty.com/ko/blog/aekun-remove-method-fengshui) | 액운 없애기부터 풍수 인테리어·액막이 부적까지 7가지 실전 액운 퇴치법 정리. 집에서 실천하는 해소법과 홍콩 다샤오옌 의식으로 나쁜 기운 걷어내기. |
| [AI 타로에서 디지털 저주까지: 온라인 초자연 체험](https://beatpetty.com/ko/blog/ai-taro-digital-supernatural) | AI 사주가 대세인 한국, 디지털 초자연 체험의 진화를 분석. AI 타로부터 온라인 저주 의식 다샤오옌까지, 기술이 만난 민속의 미래와 심리학적 효과 탐구. |
| [저주인형이란? 뜻과 만드는 법, 세계 5대 저주 전통](https://beatpetty.com/ko/blog/curse-doll-history-worldwide) | 저주인형이란 무엇이며 어떻게 만드는가. 부두교·와라닌교·홍콩 종이 인형 등 세계 5대 저주인형 전통의 역사와 심리, 온라인 저주 의식 체험법까지 정리. |
| [다샤오옌: 홍콩 저주 의식의 모든 것과 전통](https://beatpetty.com/ko/blog/dasiyanen-hongkong-ritual) | 홍콩 아경교에서 전승되는 다샤오옌(打小人) 저주 의식의 기원과 전통 팔부곡 8단계 절차, 무형문화유산 등재의 의미까지 완전 해부하는 가이드. |
| [저주 부적·봉인 부적: 부적 종류·한자·쓰는 법](https://beatpetty.com/ko/blog/jeoju-bujeok-bongin-guide) | 저주 부적, 봉인 부적, 액막이 부적의 종류와 뜻을 전통 무속·도교 문맥에서 정리. 부적 한자 구조, 경면주사 쓰는 법, 보관·소각 절차와 다샤오옌 수호 부적까지. |
| [저주 하는 법: 동서양 저주 거는 법과 푸는 법 가이드](https://beatpetty.com/ko/blog/jeoju-culture-complete-guide) | 저주 하는 법과 동서양 전통별 의식 절차를 정리. 이름·붉은 글씨·저주인형·다샤오옌 등 세계의 저주 거는 방법과 푸는 법, 온라인으로 안전하게 체험하는 법까지. |
| [저주 걸린 증상과 푸는 법: 자가 진단 10가지 징후](https://beatpetty.com/ko/blog/jeoju-symptoms-and-removal) | 저주에 걸린 10가지 징후를 자가 진단 체크리스트로 정리. 신체·정신·환경별 증상부터 노시보 효과, 액막이, 다샤오옌 8단계 의식까지 저주 푸는 방법 총정리. |
| [한국의 저주: 무속신앙과 무당·굿·부적의 세계](https://beatpetty.com/ko/blog/musok-curse-tradition-korea) | 한국의 저주는 어떻게 이루어지는가. 무속신앙의 굿·부적·무당·빙의의 구조와 의미, 한(恨)의 철학, 홍콩 다샤오옌과의 비교까지 깊이 있게 정리. |
| [세계 저주 의식 TOP 5: 문화별 저주 종류와 전통](https://beatpetty.com/ko/blog/world-curse-rituals-top-5) | 세계 5대 저주 의식과 저주 종류를 비교 분석. 홍콩 다샤오옌, 한국 액막이, 일본 우시노코쿠마이리, 아이티 부두교, 베트남 부아응아이의 역사와 특징을 상세 해설. |
### ไทย (`th`)

| Article | Summary |
| --- | --- |
| [ถอนคุณไสยด้วยตัวเอง: 7 วิธี](https://beatpetty.com/th/blog/kae-rangkwan-7-rituals) | สวดมนต์ อาบน้ำมนต์ ทำบุญ พกเครื่องราง และ打小人 — 7 วิธีแก้เคล็ดปลดผ้าคลุม พร้อมวิธีทำฉบับสมบูรณ์ |
| [อาการโดนคุณไสย: 10 สัญญาณ](https://beatpetty.com/th/blog/khunsai-signs-you-are-cursed) | 10 อาการโดนคุณไสย พร้อมวิธีแก้ที่ได้ผล — คาถาถอน สวดแก้เคล็ด และ打小人จากฮ่องกง |
| [5 พิธีสาปในตำนานเอเชีย](https://beatpetty.com/th/blog/legendary-curse-rituals-asia) | 打小人 ลงเคราะห์ 丑の刻参り 降頭 และ Voodoo — เปรียบเทียบ 5 พิธีสาปแช่งดังจากทั่วเอเชีย |
| [ลงเคราะห์ vs 打小人: คำสาปไทย-จีน](https://beatpetty.com/th/blog/longkhrao-vs-da-siu-yan) | เปรียบเทียบลงเคราะห์ไทยกับ打小人 — ต่างกันอย่างไร วัสดุ ราคา และทำไม打小人ถึงทำออนไลน์ได้ |
| [คาถาป้องกันคุณไสย: ชินบัญชร](https://beatpetty.com/th/blog/mor-phi-recommended-chants) | ชินบัญชร พาหุงมหากา คาถาพระสีวลี — 5 บทสวดที่หมอผีแนะนำ พร้อมวิธีสวดและข้อควรรู้ |
| [มูเตลูคืออะไร: คู่มือสมบูรณ์](https://beatpetty.com/th/blog/mutelu-complete-guide) | ที่มา ความเชื่อ ไสยศาสตร์ พิธีสาปแช่ง — รวมทุกเรื่องมูเตลูจาก打小人ฮ่องกงถึงเครื่องรางของขลัง |
| [สายมู! สาปแช่งแบบจีนให้ได้ผล](https://beatpetty.com/th/blog/sai-mu-must-try-chinese-ritual) | 打小人 พิธีกรรมสืบที่มาไม่ได้จากฮ่องกง — ตีกระดาษด้วยรองเท้า เผาทำลาย ปลดปล่อยความแค้น ออนไลน์ก็ทำได้ |
### Español (`es`)

| Article | Summary |
| --- | --- |
| [Brujería en América Latina: tradiciones y rituales](https://beatpetty.com/es/blog/brujeria-america-latina) | Explora las tradiciones de brujería en América Latina: Santería, Curanderismo, Brujería y más. Guía respetuosa de las creencias espirituales latinoamericanas |
| [Cómo quitar una brujería fuerte o un daño: guía completa](https://beatpetty.com/es/blog/como-quitar-un-dano) | Aprende cómo quitar un daño o una brujería con métodos tradicionales del Caribe y el mundo. Señales, diagnóstico y 7 métodos de limpieza |
| [Da Siu Yan: ritual chino de maldición de Hong Kong](https://beatpetty.com/es/blog/da-siu-yan-ritual-chino) | Da Siu Yan (打小人): el ritual chino de maldición de Hong Kong, patrimonio cultural desde 2014. Conoce sus 8 pasos tradicionales y cómo realizarlo online. |
| [Ritual o hechizo para alejar a una persona: 5 tradiciones](https://beatpetty.com/es/blog/hechizo-de-alejamiento) | ¿Ritual o hechizo para alejar a una persona de tu vida? 5 tradiciones de alejamiento de distintas culturas para apartar enemigos y personas tóxicas |
| [Hechizo del congelador: congelar a una persona](https://beatpetty.com/es/blog/hechizo-del-congelador) | Cómo congelar a una persona conflictiva con el hechizo del congelador: origen hoodoo, ingredientes, paso a paso y cómo se compara con Da Siu Yan. |
| [Limpia espiritual con huevo: 7 métodos para purificarte](https://beatpetty.com/es/blog/limpia-de-maleficio) | Cómo hacer una limpia espiritual con huevo, ruda o copal para quitar energía negativa y maleficios: 7 métodos tradicionales de México, Caribe y China. |
| [Cómo quitar el mal de ojo: en niños y adultos](https://beatpetty.com/es/blog/mal-de-ojo) | Cómo quitar el mal de ojo en niños y adultos: señales, síntomas y remedios tradicionales con huevo, oración y protección de 10 culturas |
| [Muñeco vudú: qué es, cómo se hace y el mito real](https://beatpetty.com/es/blog/muneco-vudu) | Muñeco vudu o muñeco vudú: su origen real entre poppets europeos, hoodoo y nkisi, significado de colores, cómo se hace y paralelo con Da Siu Yan. |
| [Rituales de maldición: historia y la tradición china](https://beatpetty.com/es/blog/rituales-de-maldicion) | Rituales de maldición del mundo: Da Siu Yan chino, daño caribeño, vudú haitiano y mal de ojo. Historia, comparación y cómo se practican hoy. |
| [Santería, Vudú y Curanderismo: Tradiciones de América Latina](https://beatpetty.com/es/blog/santeria-vudu-curanderismo) | Comparación respetuosa entre Santería, Vudú y Curanderismo en América Latina. Orígenes, prácticas y diferencias de tres tradiciones espirituales vivas |
| [Señales de que estás maldito: 12 síntomas y cómo limpiarte](https://beatpetty.com/es/blog/senales-estas-maldito) | ¿Cómo saber si te hicieron brujería? Descubre las 12 señales de una maldición, el diagnóstico con huevo y métodos de limpieza de tradiciones del mundo |
### Português (Brasil) (`pt-BR`)

| Article | Summary |
| --- | --- |
| [Boneco de Vudu: Origem, Como Funciona e o Mito](https://beatpetty.com/pt-BR/blog/boneco-de-vudu) | Boneco de vudu (voodoo): a origem real nos poppets europeus e no Hoodoo, o mito dos alfinetes de Hollywood e o paralelo com o ritual chinês Da Siu Yan. |
| [Como Fazer uma Simpatia Chinesa: Da Siu Yan Passo a Passo](https://beatpetty.com/pt-BR/blog/como-fazer-simpatia-chinesa-dai-siu-yan) | Aprenda a fazer Da Siu Yan (打小人), a simpatia chinesa para afastar inimigos. Guia completo com 8 passos, materiais necessários e como fazer online |
| [Como Limpar Energia Negativa: 7 Métodos da Tradição](https://beatpetty.com/pt-BR/blog/como-limpar-energia-negativa-7-metodos) | Aprenda 7 métodos tradicionais para limpar energia negativa da sua vida. Do banho de sal grosso ao ritual chinês Da Siu Yan, guia completo |
| [Despacho na Encruzilhada: Origens e Significado do Ritual](https://beatpetty.com/pt-BR/blog/despacho-encruzilhada-origens-significado) | O que é despacho na encruzilhada e o que significa encontrar um na rua? Origem, significado e o que fazer — comparado ao ritual chinês Da Siu Yan |
| [Magia Popular ao Redor do Mundo: 8 Tradições de 8 Culturas](https://beatpetty.com/pt-BR/blog/magia-popular-ao-redor-do-mundo) | Conheça 8 tradições de magia popular ao redor do mundo: simpatia brasileira, Da Siu Yan chinês, Vodu haitiano, Ushi no Koku japonês e mais |
| [Olho Gordo e Mau-Olhado: Como Se Proteger Completamente](https://beatpetty.com/pt-BR/blog/olho-gordo-mau-olhado-protecao) | Descubra o que é olho gordo e mau-olhado, como identificar quem lança e 7 métodos de proteção incluindo a simpatia chinesa Da Siu Yan |
| [Proteção Contra Inveja e Energia Ruim: Guia Completo](https://beatpetty.com/pt-BR/blog/protecao-contra-inveja-energia-ruim) | Guia completo de proteção contra inveja e energia ruim. Do sal grosso ao ritual chinês Da Siu Yan, aprenda 10 métodos para se proteger |
| [Simpatia Funciona? O Que Psicologia e Ciência Dizem](https://beatpetty.com/pt-BR/blog/simpatia-funciona-mesmo-psicologia) | Simpatia funciona? Descubra o que a psicologia, neurociência e antropologia revelam sobre rituais de magia popular — do efeito placebo à catarse emocional |
| [Simpatia para Afastar Pessoa Indesejada: 8 Passos](https://beatpetty.com/pt-BR/blog/simpatia-para-afastar-inimigos-ritual-chines) | Simpatia para afastar uma pessoa indesejada: Da Siu Yan (打小人), o ritual chinês de Hong Kong com origem não documentada. 8 passos, gratuita online. |
| [Sinais de Trabalho Feito: 12 Sinais e Como Desfazer](https://beatpetty.com/pt-BR/blog/sinais-trabalho-feito-como-desfazer) | Descubra os 12 sinais de que alguém fez trabalho feito em você e aprenda como desfazer com métodos tradicionais e o ritual chinês Da Siu Yan |
### Tiếng Việt (`vi`)

| Article | Summary |
| --- | --- |
| [Bùa Ngải Là Gì: Sự Thật Về Bùa Ngải Và Cách Bảo Vệ](https://beatpetty.com/vi/blog/bua-ngai-la-gi) | Giải mã bùa ngải — từ nguồn gốc, các loại bùa ngải phổ biến đến cách nhận biết và hóa giải. Bài viết đầy đủ nhất về bùa ngải Việt Nam |
| [Bùa Ngải VN So Với Đả Tiểu Nhân HK: So Sánh Hai Truyền Thống](https://beatpetty.com/vi/blog/bua-ngai-viet-nam-vs-da-tieu-nhan) | So sánh bùa ngải Việt Nam và Đả Tiểu Nhân Hong Kong — hai truyền thống tâm linh Á Đông cùng gốc văn hóa. Bảng phân tích đầy đủ |
| [Cách Giải Bùa Ngải Tại Nhà: 7 Cách Hóa Giải Dân Gian](https://beatpetty.com/vi/blog/cach-hoa-giai-bua-ngai-tai-nha) | Hướng dẫn 7 cách hóa giải bùa ngải tại nhà bằng muối, trầm hương, tụng kinh, lá cây, phong thủy và nghi lễ Đả Tiểu Nhân Hong Kong |
| [Cách Xả Xui Hiệu Quả: 15+ Phương Pháp Dân Gian Thực Tế](https://beatpetty.com/vi/blog/cach-xa-xui-hieu-qua) | Tổng hợp 15+ cách xả xui hiệu quả từ dân gian Việt Nam và quốc tế. Muối, trầm hương, phong thủy, cúng giải và nghi lễ Hong Kong |
| [Cúng Sao Giải Hạn: Nghi Lễ Hóa Giải Vận Xui Theo Tuổi](https://beatpetty.com/vi/blog/cung-sao-giai-han) | Hướng dẫn cúng sao giải hạn đầu năm theo tuổi. 9 sao chiếu mệnh, văn khấn, cách cúng và lịch cúng sao La Hầu, Kế Đô, Thái Bạch |
| [Đánh Kẻ Tiểu Nhân (Đả Tiểu Nhân): Nghi Lễ Hong Kong](https://beatpetty.com/vi/blog/da-tieu-nhan-nghi-le-hong-kong) | Đánh kẻ tiểu nhân là gì? Khám phá nghi lễ Đả Tiểu Nhân Hong Kong — 8 bước cổ truyền trừ kẻ xấu, ý nghĩa và cách trải nghiệm đánh tiểu nhân online miễn phí |
| [Dấu Hiệu Bị Trúng Bùa Ngải: 7 Cảnh Báo Và Cách Hóa Giải](https://beatpetty.com/vi/blog/dau-hieu-bi-trung-bua-ngai) | Nhận biết 7 dấu hiệu bị trúng bùa ngải qua cơ thể, tinh thần và vận mệnh. Kèm phương pháp hóa giải bùa ngải tại nhà theo truyền thống dân gian |
| [Đốt Vàng Mã: Ý Nghĩa Tâm Linh Của Nghi Thức Đốt Giấy Sớ](https://beatpetty.com/vi/blog/dot-vang-ma-y-nghia-tam-linh) | Tìm hiểu ý nghĩa tâm linh của đốt vàng mã trong văn hóa Việt Nam. Nghi thức, lịch sử và sự kết nối với truyền thống đốt giấy cổ truyền Á Đông |
| [Tháng Cô Hồn 2027: Cấm Kỵ Và Cách Xả Xui Rằm Tháng 7](https://beatpetty.com/vi/blog/thang-co-hon-cam-ky-xa-xui) | Tổng hợp những điều cấm kỵ tháng cô hồn 2027 và cách xả xui rằm tháng 7 an toàn, đúng truyền thống. Bảng chú giải chi tiết ngày giờ tốt xấu |
### Français (`fr`)

| Article | Summary |
| --- | --- |
| [Comment Maudire Quelqu'un : Rituels du Monde Entier](https://beatpetty.com/fr/blog/comment-maudire-quelquun) | Guide des rituels de malédiction à travers les cultures — 打小人 Hong Kong, vaudou Haïti, magie noire européenne. Anthropologie comparative |
| [Da Siu Yan : Rituel de Malédiction de Hong Kong](https://beatpetty.com/fr/blog/da-siu-yan-rituel-malediction-hong-kong) | Da Siu Yan (打小人) : rituel de malédiction de Hong Kong classé patrimoine immatériel. Les 8 étapes, le pont de l'Oie et son histoire méconnue. |
| [Désenvoûtement : Comment Briser une Malédiction](https://beatpetty.com/fr/blog/desenvoutement-briser-malediction) | Comment briser une malédiction ? Guide du désenvoûtement : bains de sel, fumigation, rituels européens et Da Siu Yan pour vous libérer d'un envoûtement. |
| [Magie noire en France : existe-t-elle vraiment ?](https://beatpetty.com/fr/blog/magie-noire-france-histoire-loi) | La magie noire existe-t-elle en France ? Ce que dit la loi, ce que les procès ont réellement jugé, et comment distinguer pratique, croyance et arnaque |
| [Poupée vaudou : origine, fabrication et mythe](https://beatpetty.com/fr/blog/poupee-vaudou) | Poupée vaudou : origine réelle (poppet, hoodoo, nkisi), anatomie, couleurs, fabrication traditionnelle et parallèle avec le Da Siu Yan. Loin d'Hollywood. |
| [Rituel de protection contre la magie noire : 7 méthodes](https://beatpetty.com/fr/blog/rituel-protection-magie-noire) | 7 rituels de protection contre la magie noire : sel, sauge, bougies, amulettes et traditions ancestrales. Guide complet de défense ésotérique |
| [10 Signes d'une Malédiction : On Vous a Jeté un Sort ?](https://beatpetty.com/fr/blog/signes-malediction-jeter-un-sort) | Reconnaissez les 10 signes qui révèlent qu'on vous a peut-être jeté un sort ou maudit. Guide diagnostique complet avec méthodes de vérification et protections |
| [Sort de vengeance : 7 rituels de malédiction dans l'histoire](https://beatpetty.com/fr/blog/sort-de-vengeance-rituels-malediction) | Histoire des sorts de vengeance à travers les cultures : defixiones romaines, poupées vaudou, Da Siu Yan, enkiri japonais. Anthropologie comparative |
| [Vaudou et malédiction : les dangers réels](https://beatpetty.com/fr/blog/vaudou-malediction-afrique-haiti) | Vaudou et dangers réels : bokors, tabous rituels, effet nocebo et arnaques. Ce que le vaudou fait vraiment — loin d'Hollywood — et comment vous protéger. |

## License

See [LICENSE](./LICENSE). The article texts themselves remain on [beatpetty.com](https://beatpetty.com) and are not included in this repository.
