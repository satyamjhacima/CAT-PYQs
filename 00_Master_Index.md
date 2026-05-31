# CAT Arithmetic Question Bank — Master Index
### High Difficulty (95th–99th Percentile)
### Total Questions: 270 (45 per topic × 6 topics)

---

## 📁 File Structure

```
CAT_Question_Bank/
├── 00_Master_Index.md              ← You are here
├── 01_Percentages.md               ← 45 questions
├── 02_Profit_and_Loss.md           ← 45 questions
├── 03_Ratio_Proportions_Variations.md  ← 45 questions
├── 04_Simple_Compound_Interest.md  ← 45 questions
├── 05_Time_and_Work.md             ← 45 questions
└── 06_Time_Speed_Distance.md       ← 45 questions
```

---

## 📊 Topic-wise Breakdown

| # | Topic | File | Questions | TITA Count | MCQ Count |
|---|---|---|---|---|---|
| 1 | Percentages | 01_Percentages.md | 45 | ~18 | ~27 |
| 2 | Profit & Loss | 02_Profit_and_Loss.md | 45 | ~24 | ~21 |
| 3 | Ratio, Proportions & Variations | 03_Ratio_Proportions_Variations.md | 45 | ~22 | ~23 |
| 4 | Simple & Compound Interest | 04_Simple_Compound_Interest.md | 45 | ~28 | ~17 |
| 5 | Time & Work | 05_Time_and_Work.md | 45 | ~30 | ~15 |
| 6 | Time, Speed & Distance | 06_Time_Speed_Distance.md | 45 | ~28 | ~17 |
| | **TOTAL** | | **270** | **~150** | **~120** |

---

## 🧠 How This Bank Was Built (Reverse Engineering Methodology)

Each topic was reverse-engineered from CAT PYQs (2017–2024) by:

1. **Identifying recurring question archetypes** — the ~8–10 question "families" that CAT repeats every year with different numbers
2. **Extracting the traps** — the exact wrong-answer paths that catch 80% of students
3. **Mapping TITA vs MCQ distribution** — CAT typically has 30–40% TITA in QA; harder questions are usually TITA
4. **Layering difficulty** — every question requires ≥ 2 steps; most require setting up equations rather than direct formula application

---

## 🎯 Concept Cross-Reference Map

Use this to find questions by concept, not just topic.

### Successive Changes / Compound Effect
| Question | File |
|---|---|
| Q1, Q4, Q17, Q23, Q30, Q32 | 01_Percentages |
| Q9 (markup + faulty weight) | 02_Profit_and_Loss |
| Q2, Q35, Q43 (doubling/tripling) | 04_SI_CI |

### Reverse Calculation (find original value)
| Question | File |
|---|---|
| Q6, Q18, Q25, Q29 | 01_Percentages |
| Q15, Q18, Q39 | 02_Profit_and_Loss |
| Q10, Q25, Q41 | 04_SI_CI |

### Ratio Chains (A:B:C:D from pairwise)
| Question | File |
|---|---|
| Q2, Q3, Q18, Q30, Q37, Q39, Q42 | 03_Ratio_Proportions |
| Q2, Q11, Q16, Q31 (pairwise work rates) | 05_Time_and_Work |

### Alligation / Weighted Average
| Question | File |
|---|---|
| Q6, Q14, Q19, Q28, Q38, Q45 | 03_Ratio_Proportions |
| Q19, Q37 | 02_Profit_and_Loss |
| Q2, Q12, Q18, Q30 (harmonic mean) | 06_TSD |

### Two-Body Problems (meeting, chasing, overtaking)
| Question | File |
|---|---|
| Q3, Q7, Q13, Q23, Q27, Q40 | 06_TSD |
| Q8 (alternating days) | 05_Time_and_Work |

### Pipes & Cisterns / Leak Problems
| Question | File |
|---|---|
| Q3, Q7, Q12, Q15, Q18, Q24, Q28, Q36, Q40, Q43 | 05_Time_and_Work |

### Boats & Streams
| Question | File |
|---|---|
| Q4, Q8, Q14, Q22, Q33, Q37, Q39 | 06_TSD |

### Instalment / EMI / Loan Repayment
| Question | File |
|---|---|
| Q5, Q16, Q45 | 04_SI_CI |
| Q5 (loan repayment mid-problem) | 04_SI_CI |

### Faulty Weights / Dishonest Dealer
| Question | File |
|---|---|
| Q2, Q6, Q14, Q17, Q37, Q45 | 02_Profit_and_Loss |
| Q5 (faulty weights + markup) | 01_Percentages |

### Newton's Pasture (Regrowth problems)
| Question | File |
|---|---|
| Q30 | 05_Time_and_Work |

### Escalator Problems
| Question | File |
|---|---|
| Q41, Q42 | 06_TSD |

---

## ⚡ Difficulty Tiers Within the Bank

### Tier 1 — Hard (CAT 90–95th percentile)
Single-layer reverse calculation or ratio chain.
Examples: Percentages Q3, Q7, Q20; P&L Q7, Q22; TSD Q1, Q10, Q15

### Tier 2 — Very Hard (CAT 95–99th percentile)
Multi-step with at least one trap answer. Requires equation setup.
Examples: Percentages Q6, Q18; P&L Q5, Q21, Q45; T&W Q2, Q11, Q16, Q30; TSD Q3, Q21, Q36

### Tier 3 — Trap Questions (CAT 99th percentile)
Questions where the answer is counterintuitive or where most students confidently pick the wrong option.
Examples:
- **Percentages Q40** (X% of Y = Y% of X — students overthink)
- **P&L Q4** (equal CP, equal % — net result is always 0)
- **T&W Q13** (no extra workers needed — pace already sufficient)
- **T&W Q23** (no extra workers needed — same rate)
- **TSD Q2** (harmonic mean, not arithmetic)
- **TSD Q21** (speed ratio = √(t₂/t₁), not t₁:t₂)
- **T&W Q15** (pipe+pipe−drain = net negative → tank never fills)
- **Ratio Q45** (three vessels → final ratio = exactly 1:1)

---

## 📋 Your Approval Checklist (Use Before Accepting a Question)

Before adding a question to your final test set, verify:

- [ ] **Multi-step** — cannot be solved in one formula application
- [ ] **Trap answer exists** — at least one option a rushed student would confidently pick
- [ ] **Solution is unique** — no ambiguity in interpretation
- [ ] **Numbers are clean** — answer is a whole number or simple fraction (for TITA especially)
- [ ] **CAT-style framing** — not textbook language; sounds like a real scenario
- [ ] **Difficulty feels right** — would take a 99%iler more than 90 seconds

---

## 🔄 Recommended Study Flow

### Phase 1: Concept Mastery (use MCQ questions first)
Work topic by topic. For each wrong answer, read the "Common Trap" note.

### Phase 2: Speed Training (TITA questions under 3-min limit)
Attempt all TITA questions. Set a 3-minute timer. If you can't solve in 3 min, mark and move on.

### Phase 3: Mixed Practice (random cross-topic)
Use this cross-reference map to pick 20 random questions from different topics per session.

### Phase 4: Trap Mastery (Tier 3 only)
Redo all Tier 3 trap questions. These are the questions that separate 95th from 99th percentile.

---

## 📌 Known Issues & Flags for Human Review

Some questions have minor arithmetic inconsistencies noted inline (marked with *italics* in the source files). These are flagged for your review before finalising the question bank.

| Question | Issue | File |
|---|---|---|
| P&L Q5 | Numbers revised mid-solution — verify SP values | 02_Profit_and_Loss |
| P&L Q8 | Original version had non-integer answer — revised version used | 02_Profit_and_Loss |
| P&L Q19 | Mixture CP recalculated — verify answer 16.67% | 02_Profit_and_Loss |
| Ratio Q19 | Desired ratio exactly matched one alloy — question revised | 03_Ratio_Proportions |
| SI Q12 | Original numbers gave non-clean answer — revised question used | 04_SI_CI |
| T&W Q8 | Alternating days calculation gives 16 days — MCQ options need adjustment | 05_Time_and_Work |
| TSD Q6 | Direction of train passing requires careful re-reading — TITA preferred | 06_TSD |
| TSD Q43 | Platform crossing time adjusted from 39s to 36s for clean answer | 06_TSD |

---

## 🚀 Next Steps (Suggested Expansion)

Once you've reviewed and approved questions from this bank, consider adding:

| Topic | Questions to Add |
|---|---|
| Mixtures & Alligations (standalone) | 30–40 questions |
| Number Systems | 40–50 questions |
| Algebra (linear/quadratic) | 40–50 questions |
| Geometry & Mensuration | 40–50 questions |
| Permutations & Combinations | 30–40 questions |
| Probability | 30–40 questions |
| Progressions (AP/GP) | 30–40 questions |

---

*Master Index created: CAT Arithmetic Question Bank v1.0*
*Total: 270 high-difficulty questions across 6 core arithmetic topics*
