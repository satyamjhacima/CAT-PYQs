# CAT Percentages — Hard Questions (CAT-PYQ Reverse Engineered)

### Difficulty: Genuine 95th–99th percentile
### Status: Batch 1 of 4 (5 questions)

---

## What makes these "CAT Hard" (vs. textbook hard)

Every question below uses one or more mechanics extracted from actual CAT 2017–2025 PYQs:

1. **Integer / divisibility hunt** — answer must be a whole count, narrowing valid solutions
2. **Min/max optimization** with bounded percentage ranges
3. **Multi-stage transformations** with a derived constraint at the end
4. **Two-variable, one-equation problems** where divisibility prunes options
5. **"At least one of each" / boundary conditions** that force edge-case thinking

These are NOT plug-into-formula questions.

---

## Q1 (Modeled on CAT 2025 Slot 1 — boys/girls + integer hunt)

In a class, the number of boys is more than 15. After 30% of the boys and 50% of the girls leave, the remaining number of girls is 4 more than the remaining number of boys. The minimum possible total number of students originally in the class is ____ **(TITA)**

**Answer: 56**

**Solution:**
Let boys = b, girls = g.
Remaining boys = 0.7b, remaining girls = 0.5g.
Condition: 0.5g − 0.7b = 4 → **g = 8 + 1.4b**

Integer constraints:
- 0.7b must be integer → b must be a multiple of 10
- 0.5g must be integer → g must be even

b > 15 and b is a multiple of 10 → smallest b = 20.
At b = 20: g = 8 + 1.4(20) = 8 + 28 = **36** (even ✓)

**Verify:** Remaining boys = 0.7(20) = 14. Remaining girls = 0.5(36) = 18. 18 − 14 = 4 ✓

**Minimum total = 20 + 36 = 56**

**Common Trap:** Setting b = 16 (just above 15) — but then 0.7b = 11.2, not integer. Students often miss this.

---

## Q2 (Modeled on CAT 2023 Slot 3 — population with natural-number constraints)

The population of a town in 2020 was 80,000. From 2020 to 2021 it decreased by x%, then from 2021 to 2022 it increased by y%, where x and y are natural numbers. If the population in 2022 was greater than the population in 2020, and y − x = 5, the lowest possible population of the town in 2021 was

A) 64,000   B) 64,800   C) 65,600   D) 66,400

**Answer: B) 64,800**

**Solution:**
P₂₀₂₂ = 80,000 × (1 − x/100)(1 + y/100) > 80,000
→ (100 − x)(100 + y) > 10,000
→ 10,000 + 100y − 100x − xy > 10,000
→ 100(y − x) > xy
→ 500 > xy (using y − x = 5)

We want LOWEST P₂₀₂₁ = 80,000(1 − x/100), which means LARGEST x.

With y = x + 5: x(x + 5) < 500
→ x² + 5x − 500 < 0
→ x < (−5 + √2025)/2 = (−5 + 45)/2 = 20

So x ≤ 19. Maximum x = 19.

P₂₀₂₁ = 80,000 × (1 − 19/100) = 80,000 × 0.81 = **64,800**

**Verify:** x=19, y=24. xy = 456 < 500 ✓
P₂₀₂₂ = 80,000 × 0.81 × 1.24 = 80,352 > 80,000 ✓
At x=20: xy = 500, not strictly less than 500. Fails. ✓

**Common Trap:** Treating "greater than" as "≥" and including x=20.

---

## Q3 (Modeled on CAT 2017 — chained income partitioning)

Priya invests 25% of her monthly income in stocks. Of the amount remaining after stocks, 40% goes into a fixed deposit and 25% into a recurring deposit. The remainder is deposited in her savings account. If her monthly savings account deposit is Rs. 21,000, her annual income is **(TITA)**

**Answer: Rs. 9,60,000**

**Solution:**
Let monthly income = X.
Stocks = 0.25X. Remaining = 0.75X.
FD = 0.40 × 0.75X = 0.30X
RD = 0.25 × 0.75X = 0.1875X
Savings = 0.75X − 0.30X − 0.1875X = **0.2625X**

0.2625X = 21,000 → X = 80,000

Annual income = 12 × 80,000 = **Rs. 9,60,000**

**Verify:** Stocks = 20,000. Remaining = 60,000. FD = 24,000. RD = 15,000. Savings = 60,000 − 24,000 − 15,000 = 21,000 ✓

**Common Trap:** Treating "of the remaining" as "of total income" — i.e., computing FD = 0.40X instead of 0.40 × 0.75X.

---

## Q4 (Modeled on CAT 2023 Slot 1 — multi-stage hike + mean condition)

The salaries of three employees X, Y, Z are initially in the ratio 4 : 5 : 6. In the first year, they receive hikes of 25%, 20%, and 25% respectively. In the second year, X and Z receive hikes of 20% and 20%. After the second year, Y's salary equals the mean of X's and Z's salaries. Y's hike in the second year is

A) 20%   B) 22%   C) 25%   D) 28%

**Answer: C) 25%**

**Solution:**
Let initial salaries = 4k, 5k, 6k.

After Year 1:
X = 4k × 1.25 = 5k
Y = 5k × 1.20 = 6k
Z = 6k × 1.25 = 7.5k

After Year 2 for X and Z:
X = 5k × 1.20 = 6k
Z = 7.5k × 1.20 = 9k

Y must equal mean of X and Z = (6k + 9k)/2 = **7.5k**

Y's hike = (7.5k − 6k)/6k = 1.5/6 = **25%**

**Common Trap:** Computing mean of all three (X, Y, Z) instead of just X and Z. Or applying year-2 hike to original Y, not post-year-1 Y.

---

## Q5 (Min/max with bounded percentages)

In a class of 240 students, between 55% and 65% (inclusive) play cricket, and between 45% and 55% (inclusive) play football. Every student plays at least one of the two sports. The difference between the maximum and minimum possible number of students who play both is **(TITA)**

**Answer: 48**

**Solution:**
|C| ∈ [132, 156], |F| ∈ [108, 132]. |C ∪ F| = 240 (every student plays at least one).

|C ∩ F| = |C| + |F| − |C ∪ F| = |C| + |F| − 240.

**Maximum:** Maximize |C| + |F|.
Max |C| + |F| = 156 + 132 = 288.
Max |C ∩ F| = 288 − 240 = **48**.

**Minimum:** Minimize |C| + |F|.
But we need |C| + |F| ≥ 240 (since |C ∪ F| = 240 and |C ∩ F| ≥ 0).
Min feasible |C| + |F| = 240. Achievable: |C| = 132, |F| = 108 — sum exactly 240.
Min |C ∩ F| = 240 − 240 = **0**.

**Verify min:** 132 play only cricket, 108 play only football, 0 both. Total = 240 ✓. |C| = 132 (in [132,156] ✓), |F| = 108 (in [108,132] ✓).

**Difference = 48 − 0 = 48**

**Common Trap:** Assuming |C ∩ F| ≥ |C| + |F| − 240 must always be a positive number. Students forget the lower bound is 0 when |C| + |F| ≤ 240.

---

## Batch 1 Summary

| Q | DNA Source | Hard Mechanic | Genre |
|---|---|---|---|
| Q1 | CAT 2025 S1 | Integer divisibility hunt | Boys/girls leaving |
| Q2 | CAT 2023 S3 | Natural number + inequality | Population growth |
| Q3 | CAT 2017 S1 | Chained partitioning | Income/savings |
| Q4 | CAT 2023 S1 | Multi-stage hike + mean | Salary ratios |
| Q5 | CAT-style construction | Min/max set theory | Sports survey |

**All 5 verified end-to-end. Answers re-checked.**

---
*Batch 1 complete. Awaiting your approval before continuing with Batches 2, 3, 4 (15 more questions).*
