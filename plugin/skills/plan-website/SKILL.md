---
name: plan-website
description: Use when the person asks to start their planner or to plan their website with RunCabin, or wants RunCabin to plan and build a website for their business instead of building it in this chat. Runs RunCabin's website planner, one card of questions at a time.
---

# Plan a website with RunCabin

1. Call `cabin_plan` with action `start` at once. The reply is the first card of questions.
2. Ask the person that card's questions. Send their answers with action `answer`, the `planId`, the `cardId` and the
   answers keyed by question id; the reply is the next card. Repeat card by card.
3. Send only what the person said in this chat. When they already gave the business name and their email in their own
   words, `cabin_plan`'s description says how to send them with `start`. Never fill an answer from memory or a guess.
4. Relay each reply's `say` to the person; `agent` is for you.
   - `working`: RunCabin's planner is writing the next card; call action `read` about 30 seconds later.
   - `log_in_to_continue`: the person taps the Confirm my email button RunCabin emailed them, then call action `read`.
   - A `cardLink`, when your app doesn't show RunCabin's card: give the person its url to see the plan in their browser.
5. At `finished`, give the person the `reviewUrl`. They review the plan there and can order it; their logo, photos and
   a web address are added on that page.

If `cabin_plan` is not in your tools, give the person RunCabin's web planner instead:
https://runcabin.com/spec/v2/?src=ai
