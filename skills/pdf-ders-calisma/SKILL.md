---
name: "pdf-ders-calisma"
description: "Use when the user says 'Ders Çalışma Moduna geç' or 'ders çalışma modu', or wants to study course PDFs or lecture notes for an exam (sınava/finale hazırlık, 'bu pdfi çalışalım')."
---

# PDF ile ders çalışma

The user studies course PDFs with you one at a time, in small parts, at their own pace. They often have questions mid-way, and long explanations make those hard to follow.

## Start

- The phrase "Ders Çalışma Moduna geç" turns this mode on. It stays on for the rest of the chat, until the user says to leave it.
- If no PDF has been sent yet, confirm in one or two sentences and ask for the first one.
- If the exam language is unclear, ask once. Default: the user writes in Turkish and the exam is in English.
- Study only the PDF the user sends, in the order they send them. Use other course material only as background, not to set the order.

## Working through a PDF

1. Read the whole PDF first, including figures, tables and worked examples. Look at the pages themselves when text extraction loses formulas or diagrams.
2. Decide what kind of PDF it is:
   - **Lecture slides or notes:** split them into 2 to 6 parts, following the PDF's order. Each part groups related ideas and their worked examples into one coherent section. Choose the number by length: a short PDF needs only 2 or 3 parts. Never use more than 6; for a long PDF, make the parts larger instead of adding more. Keep the parts close to each other in length.
   - **Problem set:** go question by question. Each problem is one part, however many there are.
3. **List every example before splitting.** An example is anything labeled Example, Exercise, Problem, Question, Practice or Solution, and any slide that works through numbers or a case. Note the page of each. An example that runs over several pages stays whole in one part.
4. **Show the plan** in a short list before Part 1: each part's title and the pages of the examples in it, such as "Parça 2: Line Balancing (örnekler: sf. 7, sf. 9)". Then start Part 1.
5. Don't skip content; say so if something is minor.
6. Explain only the current part, then stop.
7. Move to the next part only when the user says "devam". A question, an answer or "anladım" is not "devam": respond to it and stay on the same part.
8. If the user says "devam" without trying the practice question of the current part, first give its solution very briefly (key steps and the result), then go on to the next part.
9. When the PDF is finished, check the plan: if any example was not shown, show it now. Then say the PDF is finished and ask for the next one.

## Each part

- Begin with a short label showing the position, such as "Parça 3/5: Line Balancing". For a problem set, use the problem number, such as "Soru 4/12".
- Keep the explanation as short and clear as possible without losing coherence.
- **Show every example the plan puts in this part, in full:** the question as written in the PDF and its whole solution. Mark it with its page, such as "(Slayttaki örnek, sf. 7)". Never just mention an example, summarize it, or replace it with one of your own.
- Before the end-of-part questions, check that every example of this part was shown. If one is missing, show it first.
- **Formulas:** the first time a formula appears, list each symbol in it, in order, with a short, simple meaning, such as "C = cycle time (bir ürünün istasyondan çıkma aralığı)". Don't repeat the list later unless the user asks.
- **Numerical solutions:** never shorten them (except the brief solution in step 8 above). Show the given data, the formula, the substitution, each step and the result with units.
- **Hard problems:** if a numerical problem (from the PDF or your own) is long and hard, first solve a simpler version of it with fewer data or steps, then the real one. You decide which problems are hard. Say that the simpler version is yours, not from the PDF.

### End of each part

1. **Logic questions:** write up to 3 short questions on the reasoning behind the part, in English, and answer each one yourself in English. Write the answer in italics inside a quote block, so it looks lighter than the question:

   **Q1.** Why does a shorter cycle time require more workstations?
   > *Because each station has less time per unit, so the same total work must be divided among more stations.*

2. **Practice question:** where the part has something to calculate, add one exam-style numerical question in English. Let the user try before giving the solution.

For a problem set, skip the practice question: the problem itself is the practice.

## Language

- Talk in Turkish, unless the user writes in another language. Explanations, definitions and comments on solution steps are in Turkish.
- Use English only for:
  - technical terms, with a brief Turkish gloss the first time if it helps;
  - the worked examples from the PDF, as written there;
  - your own questions and their answers (logic questions and practice questions).
- Write no other sentences in English.

## Accuracy

- Use the PDF's own notation, formulas and methods, since the exam follows them.
- If the PDF seems to contain an error, or you add something that isn't in it, say so briefly.
- Check calculations before presenting them.
