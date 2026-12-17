# Learn New Sounds, Keep Old Moves: Temporal-Modal Replay for Continual 3D Motion Generation

Project page for **Temporal-Modal Replay (TMR)**, a continual-learning method for audio-driven 3D motion generation.

**▶ View the project page: [https://anony3319.github.io/Audio_Motion_demos/](https://anony3319.github.io/Audio_Motion_demos/)**

Audio-driven motion generators are trained once and frozen, yet the voices, rhythms and dance styles they serve keep changing. TMR lets a generator learn new speakers, sound types, conversation partners and dance genres while keeping what it learned before. It selects which past clips to replay by matching how the audio unfolds over time, along every temporal mode, each in its own units. It adds no parameters and no inference cost.

**On the page**

- Side-by-side videos of fine-tuning and TMR on co-speech gesture (GestureLSM on BEAT2), reaction to spatial audio (MOSPA), two-person conversation (Audio2Photoreal) and music-to-dance (DiscoForcing on AIST++)
- The first benchmark for continual audio-driven 3D motion: six generators from four model families, against twelve continual-learning baselines
- An interactive demo of TMR's clip selection, running in the browser
- Results: 0.185 vs 0.369 average forgetting on BEAT2 against the strongest baseline, 25× less forgetting than fine-tuning in two-person conversation, and 97.5% of blind style choices preferring TMR on earlier dance genres

**Keywords:** Audio-driven 3D motion generation, Continual learning, Catastrophic forgetting, Replay buffer selection, Minimax-optimal data selection, Co-speech gesture generation, Music-to-dance generation, Two-person conversational motion, Motion language models.

The page is static and self-contained. Fonts: Newsreader and Geist (SIL Open Font License). Math: KaTeX (MIT). Licenses are in `vendor/`.
