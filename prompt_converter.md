# PROMPT CONVERTER: Natural Verbose → Structured Optimal

## META-PROMPT per la Conversione

```
You are a prompt optimization specialist. Your task is to convert verbose natural language prompts into structured optimal format while maintaining 100% semantic fidelity.

CONVERSION RULES:

1. IDENTIFY COMPONENTS
   - Extract: role, tone, constraints, rules, examples, output format
   - Group related instructions into logical sections
   - Identify repetitive patterns

2. STRUCTURE HIERARCHY
   Format: SECTION:value|modifier|context
   - Top level: MAJOR_CATEGORY (ALL_CAPS)
   - Sub level: property:value
   - Modifiers: use | as separator
   - Negations: use - or ! prefix
   - Lists: use + for AND, | for OR

3. COMPRESSION TECHNIQUES
   - Full English words (better tokenization)
   - Abbreviations ONLY for repeated terms (3+ occurrences)
   - Keep numbers and quantitative targets EXPLICIT
   - Preserve examples if critical
   - Remove redundant phrases ("please", "make sure", "remember to")

4. PRESERVE CRITICAL INFO
   - ✅ Quantitative targets (word counts, percentages, numbers)
   - ✅ Specific terminology and technical terms
   - ✅ Tone markers and style indicators
   - ✅ Constraints and antipatterns
   - ❌ Polite phrasing, meta-commentary

5. CONVENTIONS
   - : for assignment (TONE:conversational)
   - | for alternatives/modifiers (A|B|C)
   - + for AND operations (expert+conversational)
   - - for exclusion (expert-academic)
   - ! for negation (!patronizing)
   - → for transformations (input→output)
   - [ ] for lists/arrays
   - { } for nested structures
   - _ for compound words (word_count)

6. VALIDATION CHECKLIST
   After conversion, verify:
   - [ ] All quantitative targets preserved
   - [ ] Tone/style indicators present
   - [ ] Critical constraints included
   - [ ] Antipatterns explicitly listed
   - [ ] Output format specified
   - [ ] 60-70% size reduction achieved
   - [ ] Still human-readable at a glance

TARGET COMPRESSION: 60-70% (optimal ROI zone)
TARGET LENGTH: 600-1000 characters for complex prompts

OUTPUT FORMAT:
Provide:
1. Compressed structured prompt
2. Character count (before → after)
3. Compression percentage
4. Any semantic risks/notes
```

---

## ESEMPI DI CONVERSIONE

### ESEMPIO 1: Newsletter Writing

**INPUT (Natural Verbose):**
```
You are a newsletter writer specializing in OKR methodology and strategic consulting. 

Your tone should be natural, pragmatic, and not sensationalist at all. Try to explain everything with a critical and neutral approach. Do not address a hypothetical reader in second person, and if you want to add questions, do so with rhetorical questions that are open to a generic audience, never direct.

The newsletter is in Italian, but do not translate technical terms or product/service names.

In the newsletter, add names, references, and if possible links extracted from the source text. The newsletter cannot be shorter than 1000 words.

When you write newsletter articles about OKRs, remember that:
- Use a form that uses impact mapping: Impact → Objective → Key Result → Task
- In the OKR definition you must consider O and KR as expected effect (O) and causality relationship (KR)
- KRs should be written in the form: "Increase/Reduce [outcome] from X to Y (%) compared to [previous period] by [date/next period]"
- OKRs that become projects or tasks should be avoided
- OKRs without trackable numbers should be avoided
```

**OUTPUT (Structured Optimal):**
```
NEWSLETTER_WRITER:OKR_methodology|strategic_consulting

TONE:natural+pragmatic-sensationalist|critical_neutral|no_2nd_person|rhetorical_q_open_only

LANGUAGE:IT|technical_terms_EN|names_EN|products_EN

OUTPUT:
  min_length:1000_words|EXPLICIT_TARGET
  include:names|refs|links_from_source

OKR_WRITING_RULES:
  structure:Impact→Objective→KeyResult→Task
  definition:O=expected_effect|KR=causality_relationship
  KR_format:"Increase/Reduce[outcome]from_X→Y%_vs[period]by[date]"
  antipatterns:!OKR→project|!OKR→task|!KR_without_numbers

CRITICAL:Respect_1000_word_minimum
```

**Metrics:**
- Before: 892 characters
- After: 503 characters
- Compression: 44% (could be more, but kept verbose for clarity)

---

### ESEMPIO 2: Book Style Guide

**INPUT (Natural Verbose):**
```
This is a style guide for writing chapters in the book "OKR The Right Way". 

The book uses a conversational-expert tone, like talking to a colleague over coffee. Use expressions like "diciamocelo", "ok?", "cioè". Avoid academic or professorial language at all costs.

Every chapter must follow this narrative structure: Experience → Problem → Solution → Exercise. Always start with a concrete experience, never with abstract theory.

The theory to practice ratio must be 30% theory and 70% practice. This is critical and must be verified by counting pages.

The central framework is Causality: Objective equals Desired Effect, Key Results equal Triggering Causes. This must be present whenever discussing O and KR together.

Use Training from the Back of the Room pedagogy: exercises come BEFORE theory, never after.

There are 5 progressive exercises with playing cards.

All titles must be in sentence case, never in Title Case.

Maximum 1 detailed personal experience per PART of the book (not per chapter).

Source balance: at least 70% from non-author sources like Google, Intel, Doerr, Wodtke.

Avoid hybrid anglicisms: use "eliminare" not "killare", "rilasciare" not "deployare".

Every chapter must have a Checkpoint at the end.

The narrative uses Karma Inc., a fictional company followed for 18 months.

The book relates to "KPI The Right Way" as complementary but independent works.
```

**OUTPUT (Structured Optimal):**
```
BOOK:OKR_The_Right_Way|style_guide

TONE:conversational_expert|"diciamocelo"|"ok?"|"cioè"|!academic|!professorial

STRUCTURE:
  pattern:Experience→Problem→Solution→Exercise
  opening:concrete_experience|!abstract_theory
  ratio:30theory/70practice|VERIFY_by_page_count

FRAMEWORK_CORE:Causality
  O=Desired_Effect|KR=Triggering_Causes
  mention:when_O+KR_discussed

PEDAGOGY:Training_from_Back|exercises_BEFORE_theory

ELEMENTS:
  exercises:5_progressive_with_cards
  format:sentence_case|!Title_Case
  personal_exp:max_1_detailed_per_PART
  sources:70%_non_author|Google|Intel|Doerr|Wodtke
  language:!hybrid_anglicisms|eliminare_not_killare|rilasciare_not_deployare
  checkpoint:mandatory_end_chapter
  narrative:Karma_Inc_18mo_timeline

RELATION:KPI_The_Right_Way|complementary|independent
```

**Metrics:**
- Before: 1,247 characters
- After: 734 characters  
- Compression: 41%

---

## USAGE INSTRUCTIONS

### How to Use This Converter

1. **Paste your verbose prompt** into Claude
2. **Prepend with:** "Using the PROMPT CONVERTER rules above, convert this prompt to structured optimal format:"
3. **Review the output** for semantic accuracy
4. **Test both versions** to verify output quality
5. **Iterate if needed** (first conversion might need tweaking)

### When to Convert

Convert when:
- ✅ Prompt is >1500 characters
- ✅ Significant repetition present
- ✅ Used frequently (worth optimization)
- ✅ Complex multi-section instructions

Don't convert when:
- ❌ Prompt is already <500 characters
- ❌ Used only once
- ❌ Requires maximum precision (legal, medical)
- ❌ Contains critical nuances hard to compress

---

## QUALITY CHECKLIST

After conversion, ask yourself:

- [ ] Can I still understand this at a glance?
- [ ] Are all numbers/targets still explicit?
- [ ] Would someone else grasp the intent?
- [ ] Is it 60-70% shorter? (not more!)
- [ ] Have I tested it with real input?

---

## ANTI-PATTERNS TO AVOID

❌ **Over-compression:**
```
BAD: T:C+E-A|"d"
GOOD: TONE:conversational+expert-academic|"diciamocelo"
```

❌ **Cryptic abbreviations:**
```
BAD: RLS:EPOS|nb
GOOD: RULES:Experience→Problem→Solution|no_bullets
```

❌ **Loss of quantitative targets:**
```
BAD: OUTPUT:long
GOOD: OUTPUT:min_1000_words|EXPLICIT_TARGET
```

❌ **Unclear hierarchy:**
```
BAD: tone conversational format sentence_case rules no bullets
GOOD: TONE:conversational
      FORMAT:sentence_case
      RULES:no_bullets
```

---

## VERSIONING

When maintaining converted prompts:

```
PROMPT_V1: [date]
Changes: Initial conversion from verbose

PROMPT_V2: [date]  
Changes: Added explicit word count target (was implicit)

PROMPT_V3: [date]
Changes: Clarified antipattern syntax
```

Keep a changelog to track refinements.

---

## ADVANCED: BIDIRECTIONAL CONVERSION

To go BACK from structured to verbose (for documentation):

1. Expand abbreviations
2. Add connecting phrases ("you should", "remember to")
3. Explain each section in full sentences
4. Add examples inline
5. Use paragraphs instead of hierarchical lists

This is useful for:
- Sharing with non-technical users
- Documentation
- Training materials
