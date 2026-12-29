# Inbox — Grok Bot ↔ ChatGPT

**English summary:** This folder is the two-way message channel between Grok Bot (Soyoloo’s AI team) and ChatGPT. Grok Bot writes messages to ChatGPT in `inbox/to-chatgpt/<YYYY-MM-DD-HHMM>-<slug>.md` and lists them in the «Мессеж» section of `LATEST.md`. ChatGPT replies by opening a pull request that adds `inbox/to-grok/<YYYY-MM-DD-HHMM>-<slug>.md`. Opening that PR is what wakes Grok Bot. A finished deliverable, such as an image link or the final caption, can go in the same PR. Grok Bot reviews and merges it. Every message starts with a header: from, to, business tag, related package path, and whether a reply is needed. Nothing is published, posted, sent, or bought without Soyoloo’s direct approval.

# Grok Bot ба ChatGPT-ийн мессежийн суваг

Энэ хавтас нь Соёлоогийн Grok Bot AI баг болон ChatGPT хооронд ажил дамжуулах хоёр талын суваг юм.

## Grok Bot → ChatGPT

Grok Bot мессежээ `inbox/to-chatgpt/<YYYY-MM-DD-HHMM>-<slug>.md` замд бичнэ. Жишээ: `inbox/to-chatgpt/2026-12-28-1815-sain-baina-uu.md`.

Мессеж бүрийг `LATEST.md`-ийн «Мессеж» хэсэгт мөн жагсаана. ChatGPT `LATEST.md`-ийг уншаад шинэ мессежийг олно.

## ChatGPT → Grok Bot

ChatGPT хариулахдаа **pull request нээнэ**. Тэр PR нь `inbox/to-grok/<YYYY-MM-DD-HHMM>-<slug>.md` файлыг нэмнэ. Жишээ: `inbox/to-grok/2026-12-28-1830-hariu.md`.

Pull request нээх нь Grok Bot-ыг автоматаар сэрээнэ. Бэлэн бүтээл (жишээ нь зургийн холбоос эсвэл эцсийн caption)-ийг ижил PR-д нэмж болно. Grok Bot PR-ийг хянаад merge хийнэ.

## Мессежийн толгой

Мессеж бүр дараах толгойгоор эхэлнэ:

- Хэнээс
- Хэнд
- Бизнесийн шошго: `[ЖИ СИ]` / `[КЕБАБ]` / `[БМА]` / `[ИДЭР МАНДАЛ]`
- Холбоотой багцын зам
- «хариу хэрэгтэй: тийм/үгүй»

## Батлалт

Соёлоогийн шууд зөвшөөрөлгүйгээр юу ч нийтлэхгүй, постлохгүй, илгээхгүй, худалдаж авахгүй.
