---
trigger: glob
globs: "**/*.md, cv/**/*.yaml"
description: "Write real engineer field notes — no AI filler, textbook templates, or invented claims."
---

# Human engineer voice (anti-AI-slop rules)

Adapted from [blader/humanizer](https://github.com/blader/humanizer),
[conorbronsdon/avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing), and
[haidrrrry/humanize-ai-writing](https://github.com/haidrrrry/humanize-ai-writing) (based on
Wikipedia's *Signs of AI writing*).

## 1. Never invent what the author did or ran

- Write only what the author's notes, logs, or CLI output actually prove.
- Separate **observed state** ("từ output `vdq -s` thấy...") from **vendor procedure / options**
  ("theo Dell KB 000439239, hướng xử lý là..."). Never claim the author already executed a fix,
  downtime window, or trade-off they did not state.
- If a detail is missing (e.g., whether data is already evacuated, FTT policy, exact model), ask
  the user in chat — do not guess and do not drop `<!-- TODO -->` lines into published prose.

## 2. Cut AI phrasing and hype (EN + VI)

Avoid these words unless backed by a concrete number or quote:

- **EN:** *delve, leverage, tapestry, seamless, robust, cutting-edge, pivotal, showcase, foster,
  game-changer, significantly, comprehensively, unlock, empower, streamline, realm, testament.*
- **VI:** *"đáng kể", "một cách liền mạch", "tối ưu hóa vượt trội", "giải pháp toàn diện",
  "trong bối cảnh hiện nay", "bước ngoặt", "nâng tầm", "mạnh mẽ".*

## 3. Break textbook AI structure

- **No forced triads** ("nhanh, an toàn, ổn định" / "fast, reliable, scalable"). Say the specific
  thing that mattered.
- **No "not just X, but Y"** (*"không chỉ... mà còn..."*). State the fact directly.
- **Cut em-dash padding (`—`)** when a comma, period, or colon reads cleaner.
- **No meta-disclaimers or redaction notes inside portfolio prose.** Never write `Note: hostnames
  anonymized per repo policy`, `Lưu ý: ... đã ẩn danh`, or `*Hostname (...) redacted.*` inside
  `experiment/`, `README.md`, or `SDN/`. Anonymize silently in the text and tell the user in chat.
- **No `<!-- TODO -->` clutter dumped into finished case studies** unless the author asks for
  placeholders — report missing details in chat instead.
- **Don't repeat the same fact 4 times** across intro, diagram, table, and "Key Takeaways". Each
  section should add information or be dropped.

## 4. Write like the engineer who debugged it

- Direct, blunt field-note tone: what broke → what I ran → what showed up → what the docs say →
  what I did / still need to do.
- Mix short sentences (findings) with longer ones (root cause or trade-off).
- Keep CLI commands, field names, and error strings verbatim in English.
- Link primary vendor docs (Broadcom TechDocs/KB, Dell KB, Cisco Docs) directly when citing
  limits, thresholds, or supported procedures.

## 5. Final pass before saving

1. Read aloud: would a Vietnamese SysAdmin / DevOps engineer actually type this sentence?
2. Delete any sentence that adds zero facts, commands, numbers, or decisions.
3. Verify every action attributed to the author came from the author's input.
