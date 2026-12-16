# Chatplace avtomatlashtirishlari — repo nusxasi

Bu papka Chatplace'dagi avtomatlashtirishlarning **faqat o‘qib olingan** nusxasi.
Chatplace'da hech narsa o‘zgartirilmagan. Avtomatlashtirishlar Chatplace'ning o‘zida
24/7 ishlashda davom etadi; bu yerdagi fayllar — hujjat, tarix va tahlil uchun.

- Manba: Chatplace MCP konnektori (`automations_list_with_stats`, `automations_get_detail`)
- Oxirgi yangilanish: 2026-12-16
- Xom JSON: `raw/`

## Holat (ish maydoni: konnektorga ulangan)

| Bot | Platforma | Bot ID | Avtomatlashtirishlar |
|---|---|---|---|
| @kosimov_study | Instagram | `01a1cab8-9ec4-7125-9229-9b632fe764f7` | 1 ta (Active) |
| @salohuddinovv | Instagram | `01a27f9e-ae41-71d8-8307-5a2ffb40d49b` | yo‘q |

## Ulanmagan — ish maydonini ulash kerak

- **Salohuddinov Life** — bu konnektorda ko‘rinmaydi (Chatplace'ning boshqa ish maydoni). Ma'lumot yo‘q.
- **Trading / Uzum Market** — bu konnektorda ko‘rinmaydi. Ma'lumot yo‘q.

Ulash uchun: o‘sha ish maydoni uchun Chatplace MCP konnektorini claude.ai → Settings → Connectors orqali ulash
(yoki mavjud konnektorga o‘sha ish maydoniga kirish berish). Ulangach, kundalik yangilanish ularni ham oladi.

---

## @kosimov_study — «+» в Директ или Комментарий

- ID: `01a1cabf-3151-72a1-b8ed-c33a689bf517` · turi: Quick Setup · holati: **Active**
- Trigger: Instagram **izoh** yoki **Direct**da quyidagilardan biri bo‘lsa:
  `+`, `++`, `+++`, `++++`, `plus`, `плюс`, `IIV`
- Qayta ishga tushish oralig‘i: 30 soniya
- Statistika (barcha vaqt): **625** kontakt → **258** konversiya → **41,28%**; oxirgi ishga tushish 2026-12-16 13:02

### Oqim (flow)

1. **Salomlashuv** (625 kishi)
   > Assalomu alaykum! 😊 Qo‘llanmaga qiziqqaningiz uchun rahmat.
   > Uni olish uchun, iltimos obuna bo‘ling va pastdagi «Obuna bo‘ldim» tugmasini bosing.
   > Agar allaqachon obuna bo‘lgan bo‘lsangiz, tugmani bosishingiz kifoya 🤍

   Tugma: **Obuna bo‘ldim✅** — 307 kishi bosdi (CTR 49,12%).
   Parallel harakat: `start-automation-…` tegi qo‘yiladi (623 kishi).
2. **Shart: Instagram obunani tekshirish** (`check_subscription`, 307 kishi)
   - Obuna bor → 3-qadam
   - Obuna yo‘q → **Tasdiqlanmadi** xabari (100 kishi):
     > Hozircha obunangiz tasdiqlanmadi 😊
     > Iltimos, @kosimov_study Instagram sahifasiga obuna bo‘lganingizni tekshirib, pastdagi «Obuna bo‘ldim» tugmasini yana bir marta bosing.

     Tugma: **Obuna bo‘ldim✅** (qayta bosish mumkin) — 88 kishi (CTR 88%) → yana 2-qadam.
3. **Rahmat + havola** (291 kishi)
   > Obunangiz uchun rahmat! 🤍
   > Qo‘llanma sizni Telegram kanalimizda kutmoqda. Pastdagi tugmani bosib, kanalga o‘ting va obuna bo‘lib, qo‘llanmani oling.
   > Sizga foydali bo‘lishini tilaymiz! 😊

   Tugma: **Qo‘llanmani olish 🤗** → https://t.me/kosimov_study — 258 kishi (CTR 88,66%).
4. **Harakatlar**: `click-link-…` tegi → **konversiya** qayd etiladi (258).

### Voronka bo‘yicha kuzatuv (faqat yuqoridagi raqamlardan)

- Eng katta yo‘qotish — 1-qadam: 625 kishidan 318 tasi «Obuna bo‘ldim» tugmasini bosmagan (~51%).
- Obuna tekshiruvi va havola bosqichlari kuchli (88% atrofida CTR).
- Shuning uchun birinchi tekshiriladigan narsa — salomlashuv xabari va tugma matni. Bu taxmin, A/B sinov bilan tasdiqlash kerak.
