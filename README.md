# CALLS-EN: an English, synthetic-speech version of the CALLS call-center dialogue corpus, with rude-caller rewrites

> **Content warning.** The rude versions of the customer lines contain profanity, insults and, in 251 lines, identity-based slurs. They were written on purpose, for research on detecting aggressive callers.
>
> **What people made and what machines made.** The Japanese source dialogues (CALLS) were written by people, and the HVB sentences in `hvb_paired/` come from transcripts of real role-played bank calls. Everything else was made by machines: the English translation and the rude rewrites by large language models, the P/A labels by AI, and every recording by text-to-speech. **No recording in this release is human speech.** The translation and the audio were checked by automatic metrics and AI reviewers. One of the authors, who speaks Japanese and English, also checked part of the translation against the Japanese and listened to part of the audio. **Nobody has checked every line or listened to the whole corpus.**

CALLS-EN is an English version of **CALLS** (STUDIES-2), the Japanese corpus of call-center dialogues built at the University of Tokyo (complaint handling and attentive listening). It contains:

- **Text.** All 1,420 dialogues (6,584 lines) translated from Japanese into English, with the original Japanese and the CALLS emotion labels.
- **Rude rewrites.** For every customer line, a *mild* and a *strong* rude version (6,601 in all), with the inserted words marked by type (intensifier, exclamation, insult, slur, ...).
- **Speech from three TTS systems,** with the same caller casting: **IndexTTS-2**, **Gemini 3.8 Flash TTS** and **Higgs Audio v3**. Each system voices every line (customer and operator), every rude rewrite, and every whole call (mono, stereo and 8 kHz telephone-band mixes).
- **Labels** for each customer line and rewrite: profanity (P) and aggression toward the operator (A), both **AI labels** (not human annotation), plus the script's emotion.
- **An HVB paired test set.** 287 real caller sentences from HarperValleyBank, each re-voiced politely, re-voiced politely in an angry tone, and rewritten into mild and strong rude versions (IndexTTS-2 only; test use).

Where to find it:

| | Where |
|---|---|
| Text, labels, metadata, documentation, a few sample clips | this GitHub repository: https://github.com/sarulab-speech/CALLS-EN |
| All audio (about 67 h of lines, plus whole calls; about 27 GB) | Hugging Face dataset https://huggingface.co/datasets/JasonYeYuhe/CALLS-EN (gated: accept the terms to download) |

## Contents

```
FILES.csv                         every published file: where it is (GitHub / HF), size, SHA-256, what it is, split, duration
text/calls_en_lines.{jsonl,csv}   6,584 lines: ids, role, emotion, Japanese, English, the rude versions, P/A labels, split
text/rude_rewrites.jsonl          6,601 rude rewrites (mild / strong) with marked edits and slur terms
metadata/clips.csv                one row per line or rewrite clip in the HF dataset (39,555), with labels and automatic quality scores
metadata/calls.csv                whole-call audio per TTS (1,420 calls x 3 TTS x mono / stereo / phone + segment timings)
metadata/caller_casting.csv       which synthetic caller voice plays each call
lexicon/slurs_en.tsv              the 24 slur terms used (from HurtLex 1.2; CC BY-NC-SA 4.0)
hvb_paired/texts.jsonl            HVB paired test set: texts, rewrites, AI labels
hvb_paired/clips.csv              HVB paired test set: one row per clip (1,147), with its text and labels
samples/                          a few clips to listen to without downloading the dataset
licenses/                         licence texts of the TTS systems whose outputs are included
```

To check a download, compare sizes and SHA-256 hashes with `FILES.csv` (the file does not list itself).

Audio layout on Hugging Face:

```
audio/<tts>/lines/<dialogue_id>/<utt_id>.wav               clean lines (customer and operator)
audio/<tts>/rude/<dialogue_id>/<utt_id>.{mild,strong}.wav  rude rewrites (customer)
audio/<tts>/calls/<dialogue_id>/call_{mono,stereo,phone}.wav, segments.json
audio/indextts2/hvb_paired/<hvb_call_id>/{hp.*.wav, hp.*.{mild,strong}.wav, ha.*.wav}
```

`<tts>` is `indextts2`, `gemini` or `higgs3`. Sample rates: IndexTTS-2 22.05 kHz; Gemini and Higgs v3 24 kHz; `call_phone.wav` 8 kHz. All mono except `call_stereo.wav` (customer left, operator right).

## Size

Measured from the audio files (hours, number of clips):

| TTS | Clean, customer | Clean, operator | Rude, mild | Rude, strong | Lines in all |
|---|---|---|---|---|---|
| IndexTTS-2 | 4.71 h (3,312) | 4.67 h (3,272) | 5.69 h (3,308) | 5.78 h (3,293) | 20.84 h (13,185) |
| Gemini 3.8 Flash TTS | 5.71 h (3,312) | 4.83 h (3,272) | 7.01 h (3,308) | 7.00 h (3,293) | 24.56 h (13,185) |
| Higgs Audio v3 | 4.91 h (3,312) | 5.02 h (3,272) | 6.02 h (3,308) | 6.06 h (3,293) | 22.01 h (13,185) |

Whole calls repeat the same lines with pauses and are not counted above. CALLS has 600 P-dialogues (positive attentive listening, 4 turns) and 820 S-dialogues (complaint handling, 2 to 12 turns, 16 topics).

## How it was made

1. **Source.** The text of CALLS (`dialogues.xml`): speaker, emotion label (neutral / happy / angry / sad) and Japanese line. CALLS recorded only the operator (one professional voice actor); **customer emotions are script labels only**, and P-dialogue callers have no gender. **No CALLS audio is used or included**, and no voice is cloned from the CALLS voice actor.
2. **Translation.** Qwen3.5-122B-A10B (FP8), dialogue by dialogue, with a topic glossary and phrasebook. Each line was translated, back-translated, checked, revised by the translator, and checked again. Afterwards the whole corpus was reviewed twice: by Claude and by Gemini. Claude subagents then judged every flagged line blind; 941 lines were changed and 103 meaning errors were fixed. On a random sample of 30 dialogues, 96.7% of lines were judged clean. **All reviewers were AI models.**
3. **Rude rewrites.** For each customer line, the same model wrote a mild and a strong version. It followed a plan of edit devices drawn by code (intensifier, exclamation, wh-question, substitution, comment, insult, slur). Code checks and an LLM judge then checked that each version is natural, keeps the meaning and fits the line's emotion. Failed versions went through up to two retry passes. Of 6,624 line × level versions, 6,601 passed; for the rest, only the clean line exists. Slurs appear only at the strong level, in 25% of angry lines (251 lines). The terms come from HurtLex, because the model will not write slurs itself. Each edit is stored with its type and character span.
4. **Labels.** Every customer line and rewrite has two labels: P (the line contains profanity) and A (the customer is aggressive toward the operator). *Rude* = A, or P with the emotion angry.
   - **Test lines:** three blind votes each by Claude, following a written guideline (version 1). Only unanimous labels count.
   - **Train and dev lines:** one blind AI vote, checked against a word list; where the two disagree, two more votes are taken and the majority wins.
   - **These are AI labels, not human annotation.** In a 60-line blind sample, one person's judgements agreed with the rude rule on 87% of lines.
5. **Voices.**
   - Callers come from a pool of 86 synthetic voices (36 female, 50 male). Each was designed from a made-up text description (age, pitch, voice quality, pace; General American accent) with Qwen3-TTS VoiceDesign. The pool was chosen so the voices are as unlike each other as possible.
   - Each call has one caller voice (`metadata/caller_casting.csv`), and the same call has the same caller in all three TTS versions.
   - In IndexTTS-2 and Higgs v3 the operator is one voice everywhere, built from Qwen3-TTS's preset voice "Serena".
   - In Gemini, each pool voice is mapped to a Gemini prebuilt voice of the same gender and the nearest age, and the operator is the preset voice "Sulafat".
   - **No voice imitates a real person.**
6. **Speech.** Every line was generated as several takes. One take was kept automatically:
   - **Reading.** Whisper large-v3-turbo had to read it correctly (WER ≤ 0.1) at a normal speaking rate.
   - **Voice.** A speaker model (ECAPA) had to recognise the take as the intended voice.
   - **Anger.** For angry lines, the take judged angriest by an arousal/valence model was kept, provided it still passed the voice check.

   How each system was used:
   - **IndexTTS-2.** Timbre comes from the voice's calm reference and emotion from an emotion reference of the same voice. Angry lines got extra takes that took their emotion from a designed angry clip ("anger+").
   - **Gemini 3.8 Flash TTS.** Called through Google Cloud. The line text is read verbatim, and the tone is given as a style instruction.
   - **Higgs Audio v3.** Run without its emotion tag, which keeps the caller's voice stable; emotional lines got extra takes ("emo+").
7. **Whole calls** are the picked lines placed in order with short pauses (`segments.json` gives each line's start and end).

## Automatic quality measures (customer lines; nobody has listened to the whole corpus)

From each system's 6,601 rude clips and its own clean clips of the same lines:

| | IndexTTS-2 | Gemini 3.8 Flash TTS | Higgs Audio v3 |
|---|---|---|---|
| WER, rude / clean (Whisper large-v3-turbo) | 0.0059 / 0.0054 | 0.0133 / 0.0045 | 0.0078 / 0.0032 |
| UTMOS, rude / clean | 4.12 / 4.16 | 3.57 / 3.86 | 4.42 / 4.41 |
| Caller recognised as their own voice, all / angry lines | 0.994 / 0.980 | 0.917 / 0.849 | 0.997 / 0.996 |
| Every added rude word heard by Whisper | 0.963 | 0.952 | 0.974 |
| Angry-labelled lines heard as angry (emotion2vec+), rude / clean | 0.93 / 0.64 | 0.74 / 0.32 | 0.54 / 0.12 |

What this means for users:
- **The three systems differ most in anger.** IndexTTS-2 carries the scripted anger best. Higgs v3 sounds cleanest and keeps voices most stable but carries little anger; in its clean lines, the angry label mostly says what the script asks for, not what is heard. Gemini lies between the two, and its caller voices drift more than the others'.
- **Rude clips are heard as angrier than their clean partners in all three systems**, also for lines labelled calm, so a clean/rude pair differs in more than its words.
- **Gemini sometimes changes offensive words.** Gemini did not always read offensive words verbatim. One listener found a slur replaced by "you know", and "freaking" softened to "frigging". Use `rude_words_all_heard` / `rude_words_lost` in `metadata/clips.csv` to filter such clips (all systems have some, often spelling variants such as "you are" for "you're").
- **Operator voice.** In Gemini, the operator voice varies a little more from line to line than our consistency rule allows (just under the threshold). IndexTTS-2 and Higgs v3 pass it.

`metadata/clips.csv` gives per clip: WER, Whisper transcript, UTMOS, emotion heard, speaker match, and whether every added rude word was heard (customer clips only).

## Splits

Customer lines are split **by caller voice** (80 / 10 / 10 within each gender), so no voice and no call appears in two splits, and the split is the same in all three TTS versions. That gives 7,818 / 1,023 / 988 labelled customer clips (clean + rude) per TTS for train / dev / test. Operator lines follow the split of their call.

## HVB paired test set (`hvb_paired/`)

This set tests whether a detector judges the *words* of a real caller or the fact that the speech is real.
- **Source lines.** 287 caller sentences (6 to 25 words, clean Whisper reading) from the 8 test callers of HarperValleyBank (HVB; 200 calls; role-played bank calls).
- **Four clips per sentence** (one sentence has no mild version, so 1,147 clips in all):
  - the polite words with a calm voice (`hp.*`)
  - the polite words with an angry voice (`ha.*`)
  - a mild rude rewrite (`hp.*.mild`)
  - a strong rude rewrite (`hp.*.strong`)

  The rewrites are angry in tone.
- **How it was made.** Rewrites were made by the same model and pipeline as the CALLS-EN rewrites, with no slurs. All clips were voiced by IndexTTS-2 with the CALLS-EN caller pool. **No HVB audio, voice or speaker embedding was used.**
- **Who said what.** The rude rewrites were never said by any HVB speaker. Names in the lines are HVB's role-play names.
- **Labels and use.** P/A labels come from the same AI procedure. The set is meant for testing only.

## Terms of use and licences

Downloading the audio requires accepting these terms on Hugging Face:

1. **Research and non-commercial use only.**
2. **Do not use the audio to train, fine-tune or improve speech, audio or language generation models** (TTS, voice conversion, speech LLMs, etc.).
   - The Higgs v3 licence forbids this for its outputs.
   - Google's terms forbid using Gemini outputs to build similar or competing models.
   - The IndexTTS-2 licence allows its outputs to improve only non-commercial models.
   - Non-generative research classifiers (e.g. aggression detectors) are fine.
3. **Follow the licence of each TTS system whose audio you use** (texts in `licenses/`), and keep their notices (see `NOTICE`).
4. **Do not present the audio as human speech**, and do not use it to harass, deceive or impersonate anyone.

Component licences:

| Component | Licence / terms |
|---|---|
| English translation and Japanese source text (`text/calls_en_lines.*`, `en`, `ja`) | CC BY-SA 4.0, as the CALLS text it is derived from (© CALLS authors; CALLS asks for research use only) |
| Rude rewrites, labels and metadata made by us | CC BY-SA 4.0 |
| `lexicon/slurs_en.tsv` (terms from HurtLex 1.2) | CC BY-NC-SA 4.0 (Bassignana, Basile, Patti 2018) |
| HVB sentences in `hvb_paired/` | CC BY 4.0 (HarperValleyBank, Gridspace); rewrites by us, CC BY-SA 4.0 |
| Audio, IndexTTS-2 | bilibili Model Use License (`licenses/bilibili-Model-Use-License-IndexTTS-2.txt`); outputs may improve only IndexTTS or non-commercial models |
| Audio, Higgs Audio v3 | Boson Higgs TTS 3 Research and Non-Commercial License (`licenses/Higgs-TTS-3-LICENSE.txt`) |
| Audio, Gemini 3.8 Flash TTS | Generated through Google Cloud; Google Cloud Service Specific Terms and the Generative AI Prohibited Use Policy apply |

Any modifications made to the original model in this Derivative Work are not endorsed, warranted, or guaranteed by the original right-holder of the original model, and the original right-holder disclaims all liability related to this Derivative Work. *(Required by the IndexTTS-2 licence; we did not modify the model, but its licence treats generated outputs as derivative works.)*

This audio was created in part with Boson AI's Higgs Audio (https://www.boson.ai/higgs-audio). Built with Higgs TTS 3 licensed from Boson AI USA, Inc.

## Limitations

- **Machine translation.** A person (an author who speaks Japanese and English) checked only part of it. Some lines may read unnaturally, and a few meaning errors may remain.
- **Automatic labels and scores.** Emotion labels are script labels, P/A labels are AI labels, and quality is measured by automatic models. The anger a clip carries depends on the TTS system (see the table above).
- **Synthetic speech only.** It does not contain real angry callers, telephone channels other than a simple 8 kHz downsample, overlapping speech or background noise.
- **Offensive content by design.** The rewrites were written to sound like a rude caller in context. They are not examples of real customers' language.

## Citation

If you use CALLS-EN, please cite the CALLS corpus and this dataset:

- CALLS / STUDIES-2: Y. Saito, E. Iimori, S. Takamichi, K. Tachibana, H. Saruwatari, "CALLS: Japanese Empathetic Dialogue Speech Corpus of Complaint Handling and Attentive Listening in Customer Center," INTERSPEECH 2023 (arXiv:2305.13713). Project page: https://sython.org/Corpus/STUDIES-2/
- HarperValleyBank: M. Wu et al., "HarperValleyBank: A Domain-Specific Spoken Dialog Corpus," arXiv:2010.13929.
- HurtLex: E. Bassignana, V. Basile, V. Patti, "Hurtlex: A Multilingual Lexicon of Words to Hurt," CLiC-it 2018.
- CALLS-EN: Saruwatari–Saito Lab, The University of Tokyo, 2026. https://github.com/sarulab-speech/CALLS-EN
