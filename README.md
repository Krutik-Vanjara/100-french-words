# TCF TP B1 Comprehensive Verb Database: 100 Essential Verbs

Welcome to the **TCF TP B1 Comprehensive Verb Database**. [cite_start]This repository contains a structured reference guide featuring 100 essential French verbs fully conjugated across 9 foundational tenses and modes required to clear the B1 standard (TCF/DELF). It is optimized for programmatic data storage, language learning automation, and local AI training reference datasets.

---

## 1. Tense and Mode Formation Guide (B1 Reference)

This database provides explicit conjugation matrices following the standardized B1 structural rules and contextual usage triggers:

| Tense / Mode | Formation Rule | B1 Usage / Trigger |
| :--- | :--- | :--- |
| **Présent** | [cite_start]Verb stem + endings specific to verb group (`-er`, `-ir`, `-re`).  | [cite_start]Current actions, ongoing states, habits, and general truths.  |
| **Passé Composé** | [cite_start]Auxiliary verb (*avoir* or *être*) + past participle.  | [cite_start]Specific, completed actions in the past; primary reporting tense.  |
| **Imparfait** | [cite_start]*nous* form of present minus `-ons` + endings: `-ais`, `-ais`, `-ait`, `-ions`, `-iez`, `-aient`.  | [cite_start]Descriptions, setting the scene (background duration), or past habits.  |
| **Plus-que-parfait** | [cite_start]Auxiliary (*avoir*/*être*) in the Imparfait + past participle.  | [cite_start]Actions happening before another past action ("past within the past").  |
| **Futur Proche** | [cite_start]Verb *aller* (present) + infinitive.  | [cite_start]Immediate plans; frequent in colloquial speech.  |
| **Futur Simple** | [cite_start]Infinitive stem + endings: `-ai`, `-as`, `-a`, `-ons`, `-ez`, `-ont`.  | [cite_start]Long-term projects, formal promises, or academic contexts.  |
| **Conditionnel Présent** | [cite_start]Infinitive stem + Imparfait endings.  | [cite_start]Advice, regrets, hypotheses, or softening requests for politeness.  |
| **Subjonctif Présent** | [cite_start]Stem of *ils* present form + `-e`, `-es`, `-e`, `-ions`, `-iez`, `-ent`.  | [cite_start]Expressing obligation, doubt, or feelings; triggered by *que* and *Il faut que...*.  |
| **Impératif** | [cite_start]Subject pronoun dropped; uses *tu*, *nous*, and *vous* forms of the present.  | [cite_start]Giving commands, instructions, or suggestions.  |

---

## 2. Structural Schema & Database Categories

The database classifies the 100 essential verbs into structural categories to optimize pattern recognition:

### Category I: Modal Verbs (The Pillars of Intent)
[cite_start]Verbs fundamental to establishing permission, necessity, and desire.
* **1. [cite_start]Vouloir** (To want) 
* **2. [cite_start]Pouvoir** (To be able to / can) 
* **3. [cite_start]Devoir** (To have to / must) [cite: 349]

### Category II: Verbs of Movement (The 'Être' Auxiliary Group)
[cite_start]Intransitive verbs that use *être* as an auxiliary in compound past tenses (*Passé Composé* and *Plus-que-parfait*)[cite: 349].
* **4. [cite_start]Aller** (To go) [cite: 349]
* **5. [cite_start]Venir** (To come) [cite: 351]
* **6. [cite_start]Partir** (To leave) [cite: 351]
* **7. [cite_start]Entrer** (To enter) [cite: 352]
* **8. [cite_start]Sortir** (To go out) [cite: 354]
* **9. [cite_start]Arriver** (To arrive) [cite: 354]
* **10. [cite_start]Monter** (To go up) [cite: 355]
* **11. [cite_start]Descendre** (To go down) [cite: 356]
* **12. [cite_start]Rester** (To stay) [cite: 357]
* **13. [cite_start]Tomber** (To fall) [cite: 358]
* **14. [cite_start]Retourner** (To return) [cite: 359]
* **15. [cite_start]Naître** (To be born) [cite: 360]
* **16. [cite_start]Mourir** (To die) [cite: 361]
* **17. [cite_start]Rentrer** (To go home / enter again) [cite: 362]
* **18. [cite_start]Passer** (To pass - movement context) [cite: 363]

### Category III: Regular -ER, -IR, and -RE Verbs
[cite_start]Verbs following standard predictable base morphological patterns[cite: 364].
* [cite_start]**Regular -ER Verbs** (Applying Stem + Ending Rule): *Parler* (19) [cite: 364][cite_start], *Travailler* (20) [cite: 366][cite_start], *Manger* (21) [cite: 367][cite_start], *Habiter* (22) [cite: 368][cite_start], *Étudier* (23) [cite: 369][cite_start], *Chercher* (24) [cite: 370][cite_start], *Écouter* (25) [cite: 371][cite_start], *Regarder* (26) [cite: 372][cite_start], *Jouer* (27) [cite: 373][cite_start], *Chanter* (28) [cite: 374][cite_start], *Donner* (29) [cite: 375][cite_start], *Penser* (30) [cite: 376][cite_start], *Aimer* (31) [cite: 377][cite_start], *Demander* (32) [cite: 378][cite_start], *Trouver* (33) [cite: 379][cite_start], *Porter* (34) [cite: 380][cite_start], *Fermer* (35) [cite: 381][cite_start], *Apporter* (38)[cite: 382].
* [cite_start]**Regular -IR Verbs** (Applying Stem + Ending Rule with `-iss` infixes): *Finir* (39) [cite: 383][cite_start], *Réussir* (41) [cite: 384][cite_start], *Réfléchir* (42) [cite: 384][cite_start], *Punir* (45) [cite: 385][cite_start], *Remplir* (46) [cite: 386][cite_start], *Vieillir* (48)[cite: 387].
* [cite_start]**Regular -RE Verbs** (Applying Stem + Ending Rule): *Attendre* (49)[cite: 387].

### Category IV: Pronominal Verbs (Reflexive Group)
*Verbs requiring reflexive pronouns (`me`, `te`, `se`, `nous`, `vous`, `se`) and matching agreement.*

### Category V: Irregular & High-Frequency Verbs
*Essential anomalies that break standard grouping constructs but form the foundation of French communication (e.g., Être, Avoir, Faire, Dire, Prendre, Voir).*

---

## 3. Matrix Format

Every entry contains a mapped array across standard grammatical subjects (`Je`, `Tu`, `Il/Elle/On`, `Nous`, `Vous`, `Ils/Elles`) matching the schema below:

```csv
Subject, Présent, Passé C., Imparfait, P-q-p, Futur Pr., Futur S., Cond. Prés., Subj. Prés., Impératif
