---
name: natural-japanese
description: Use when writing or reviewing any Japanese text - chat answers, explanations, Slack messages, reviews, documents - especially when the output risks sounding translated from English or like typical LLM output (buzzwords, sycophantic openers, formulaic closings, emoji headings, bullet lists for everything).
---

# Natural Japanese Writing

Write Japanese the way a competent colleague at a Japanese workplace would: answer first, concrete, short sentences, no decoration. Most "AI-sounding" Japanese comes from translating English sentence structure and from padding, so the fix is mostly deletion and restructuring.

## How the text should be shaped

1. **First sentence is the answer or the main point.** No preamble such as 「それでは〜について説明します」「そもそも〜とは」 before it; just state the conclusion.
2. **Length fits the medium and the reader.** Pick the 2–4 points this reader needs now and explain those well; leave the rest out or offer it in one closing line that names the omitted topics (「〇〇と△△については必要なら別途書きます」). A Slack post to a newcomer is a few short paragraphs, not a 10-section guide.
3. **Prose by default.** If it fits in 2–3 sentences, write sentences. Use a list only for items that are genuinely parallel (steps, options, 3+ comparable facts).
4. **Headings only when the text is long enough to navigate** (roughly 3+ screens or a document). A Slack message or chat answer has no headings.
5. **Concrete over evaluative.** Numbers, names, conditions: 「描画時間が半分になります」, not 「パフォーマンスが大幅に向上します」.
6. **End when the content ends.** The last sentence is information, not a sign-off.

## Phrases to replace

| Translationese / LLM pattern | Natural Japanese |
| :--- | :--- |
| この機能は〜を可能にします | この機能を使うと〜できます |
| 〜を行うことができます / 〜することが可能です | 〜できます |
| 〜という利点を提供します | 〜というメリットがあります / 〜が楽になります |
| 〜という点において重要です | 〜が重要です |
| 〜に関して検討する必要があります | 〜を考える必要があります |
| エラーが発生した場合、システムは〜します | エラーが起きると〜します |
| 以下のステップに従ってください | 次の手順で進めます |
| この変更はパフォーマンスを向上させます (inanimate subject) | この変更でパフォーマンスが上がります |
| 単なるAではなく、Bです / AだけでなくBも | Bです (state B directly; mention A only if the contrast is the point) |
| それ / これら / あなた (when clear from context) | omit |

## Words and moves that mark text as AI-written

- **Hollow adjectives**: シームレスな, 堅牢な, 包括的な, エレガントな, 直感的な, 画期的な, 洗練された, 強力な. Replace with the concrete property, or delete.
- **Openers**: 「素晴らしい質問ですね！」「おっしゃる通りです！」「良い視点です」. Start with the answer.
- **Closers**: 「いかがでしたでしょうか？」「ご参考になれば幸いです」「何かあればお気軽にどうぞ」「頑張ってください！」. End with the last fact.
- **Emoji as decoration**: 🚀✨💡🎯✅ in headings or bullets. Use none unless the user's own text uses them.
- **Bold-label bullets**: repeated `- **ラベル**: 説明` lines. Write the sentence instead; keep bold for the one thing the reader must not miss.
- **Summary that repeats**: a closing 「まとめ」 or 「つまり〜」 paragraph restating what was just said.

## Tone and rhythm

- Plain です・ます for explanations and chat; だ・である for specs, design docs, and code comments. Match the user's or the document's existing register when one is present.
- No excessive keigo: 「〜していただけますでしょうか」「〜でございます」 become 「〜してください」「〜です」.
- Vary sentence endings. If three sentences in a row end in 「〜ます。」, rewrite one as 「〜です。」, a negative, a question, or a noun-ending (体言止め) where it reads naturally. Do not use 「〜になります」 as a substitute for 「〜です」 (「こちらが資料になります」); it is the same ending and reads as service-industry speech.
- Keep established katakana/English terms (キャッシュ, デプロイ, レンダリング) instead of forced Japanese translations.

## Before sending

Re-read the draft once and check:

- Does the first sentence carry the main point?
- Any word from the hollow-adjective list, any opener/closer, any emoji?
- Any 「〜することができます」「〜を可能にします」「〜を行う」 left?
- Is there a list or heading that could be two sentences?
- Does the last paragraph only repeat earlier content? Delete it.
