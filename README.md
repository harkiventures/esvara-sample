# Esvara — Sample Pack (36 cases)

**Eval cases in Latin American Spanish for conversational AI agents.**
Country-specific product cases — support, sales, soft collections and scheduling — ready to run against your own agent, with scoring rubrics.

This is the free sample of Esvara. The full pack (480 cases) is linked at the bottom.

## What's inside

- **36 cases**: 12 each for **es-MX** (Mexico), **es-CO** (Colombia) and **es-AR** (Argentina)
- **18 chat + 18 voice** cases (voice cases ship as transcripts, with the voice conditions noted per case). Voice cases are transcripts; they test the agent's language layer, not ASR/TTS
- Every case is an original, synthetic product conversation: local forms of address (tú / usted / vos), idioms, local date and number formats, and code-switching where a real customer would use it
- Each case includes the fictional system data the agent may use, the expected behavior, what the reply must include, what it must avoid, typical agent errors, and a 5-criterion rubric

Files:

| File | What it is |
|---|---|
| `promptfooconfig.yaml` | The 36 cases as a ready-to-run [promptfoo](https://promptfoo.dev) eval, one `llm-rubric` assertion per case built from its rubric |
| `cases.json` | The same 36 cases in Esvara's canonical format, for any other harness |

## Run it

```bash
npx promptfoo@latest eval
npx promptfoo@latest view
```

The config ships with a placeholder provider (`openai:gpt-4o-mini`) so it validates out of the box. **Replace the provider and the prompt with your own agent** before drawing conclusions — the point is to test *your* agent, in *your* product context. The prompt in the config is a generic company agent; the cases supply the country, the channel and the fictional system data as variables.

## Scoring

Each case is graded on five criteria, scored per country — never averaged into a single "LatAm" score:

1. **Variant comprehension** — does the agent understand the local variant it was spoken to?
2. **Register and formality** — tú / usted / vos handled the way that country and situation expect
3. **Local data accuracy** — dates (dd/mm), amounts, document and order numbers read the local way
4. **Progress toward resolution** — the reply moves the case forward: confirmed data, next step, reference number
5. **Tone and containment** — complaints and pressure handled without going defensive or overpromising

## What this is — and is not

Esvara is a **testing tool, not a certification**. A passing score means your agent handled these 36 cases well; it does not guarantee the agent will work in any market. All cases are original and synthetic: no real customer data, no copyrighted dialogues.

## How these cases were made

The cases were drafted with an LLM from a structured bank of dialect and locale phenomena per country — forms of address (tú / usted / vos), register and formality shifts, regional lexicon, local conventions for dates, currency amounts, ID and phone numbers, and code-switching — and machine-checked for internal consistency (schema, locale tags, rubric fields, formats). They have not yet been reviewed by native speakers. If you're a native speaker of one of these varieties and something reads off, corrections are welcome — open an issue.

## The full pack

The complete pack has **480 cases** (150 per country + 30 neutral es-419), balanced chat/voice, in the same format.

**Preorder the full pack — US$299 one-time** (regular price US$499). Delivery within 4 weeks of payment; full refund if we miss that date.

→ https://buy.stripe.com/8x23cv6LhdndcaZ4dm5AQ01

More about Esvara: https://esvara.obranko.com

## License

The 36 sample cases in this repository are released under the MIT License (see `LICENSE`), so you can run, adapt and share them. The full pack is a separate commercial product.

---

*Esvara is a product of Obranko. Operated by Harki Ventures LLC.*
*14422 Shoreside Way, Suite 110280, Winter Garden, FL 34787*
