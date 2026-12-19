# Part D: Apriori (draft working, rewrite in your own words)

10 transactions. Minimum support = 30% -> at least **3** transactions. Minimum confidence = 70%.
Abbreviations: N = Nasi Lemak, T = Teh Tarik, R = Roti Canai, K = Kuih, M = Milo.

## D1. Frequent itemsets

**C1: candidate 1-itemsets** (count every item)

| Itemset | Count | Support |
|---|---|---|
| {N} | 6 (T1, T2, T4, T6, T7, T9) | 60% |
| {T} | 7 (T1, T2, T3, T4, T7, T8, T9) | 70% |
| {R} | 5 (T1, T3, T5, T7, T8) | 50% |
| {K} | 5 (T4, T6, T7, T9, T10) | 50% |
| {M} | 3 (T3, T5, T10) | 30% |

**L1:** all five items have count >= 3, so none is removed: {N}, {T}, {R}, {K}, {M}.

**C2: candidate 2-itemsets** (every pair from L1; all 1-item subsets are frequent, so nothing is pruned by the Apriori property at this step)

| Itemset | Count | Support | Result |
|---|---|---|---|
| {N, T} | 5 | 50% | keep |
| {N, R} | 2 | 20% | removed: below min support |
| {N, K} | 4 | 40% | keep |
| {N, M} | 0 | 0% | removed: below min support |
| {T, R} | 4 | 40% | keep |
| {T, K} | 3 | 30% | keep |
| {T, M} | 1 | 10% | removed: below min support |
| {R, K} | 1 | 10% | removed: below min support |
| {R, M} | 2 | 20% | removed: below min support |
| {K, M} | 1 | 10% | removed: below min support |

**L2:** {N, T} 5, {N, K} 4, {T, R} 4, {T, K} 3.

**C3: candidate 3-itemsets** (join L2 itemsets that share an item)

| Itemset | Its 2-item subsets | Result |
|---|---|---|
| {N, T, K} | {N, T} yes, {N, K} yes, {T, K} yes | all frequent, so count it: **3 (T4, T7, T9) = 30%, keep** |
| {N, T, R} | {N, R} is **not** in L2 | **pruned by the Apriori property** (not counted) |
| {T, R, K} | {R, K} is **not** in L2 | **pruned by the Apriori property** (not counted) |

**L3:** {N, T, K} with count 3.

**C4:** a 4-itemset needs four frequent 3-itemsets; L3 has only one, so no candidate exists. **Stop.**

Summary: removed for failing minimum support: 6 pairs (C2). Removed by the Apriori property without counting: {N, T, R} and {T, R, K}.

(Why {N, T, R} is pruned: if {N, T, R} were frequent, every subset including {N, R} would have to be frequent. {N, R} appears in only 2 transactions, so {N, T, R} cannot reach 3.)

All frequent itemsets: L1 (5) + L2 (4) + L3 (1) = 10.

## D2. Association rules

Support(rule) = count(A and B) / 10. Confidence = count(A and B) / count(A). Lift = confidence / support(B).
Rules come from the frequent itemsets of size >= 2: each 2-itemset gives 2 rules, the 3-itemset gives 6 rules, so 4 x 2 + 6 = **14 rules**.

| # | Rule | Itemset count | Support | Confidence | Lift | Meets 70%? |
|---|---|---|---|---|---|---|
| 1 | N -> T | 5 | 50% | 5/6 = 83.3% | 0.8333/0.7 = 1.1905 | **Yes** |
| 2 | T -> N | 5 | 50% | 5/7 = 71.4% | 0.7143/0.6 = 1.1905 | **Yes** |
| 3 | N -> K | 4 | 40% | 4/6 = 66.7% | 0.6667/0.5 = 1.3333 | No |
| 4 | K -> N | 4 | 40% | 4/5 = 80.0% | 0.8/0.6 = 1.3333 | **Yes** |
| 5 | T -> R | 4 | 40% | 4/7 = 57.1% | 0.5714/0.5 = 1.1429 | No |
| 6 | R -> T | 4 | 40% | 4/5 = 80.0% | 0.8/0.7 = 1.1429 | **Yes** |
| 7 | T -> K | 3 | 30% | 3/7 = 42.9% | 0.4286/0.5 = 0.8571 | No |
| 8 | K -> T | 3 | 30% | 3/5 = 60.0% | 0.6/0.7 = 0.8571 | No |
| 9 | {N, T} -> K | 3 | 30% | 3/5 = 60.0% | 0.6/0.5 = 1.2000 | No |
| 10 | {N, K} -> T | 3 | 30% | 3/4 = 75.0% | 0.75/0.7 = 1.0714 | **Yes** |
| 11 | {T, K} -> N | 3 | 30% | 3/3 = 100% | 1.0/0.6 = 1.6667 | **Yes** |
| 12 | N -> {T, K} | 3 | 30% | 3/6 = 50.0% | 0.5/0.3 = 1.6667 | No |
| 13 | T -> {N, K} | 3 | 30% | 3/7 = 42.9% | 0.4286/0.4 = 1.0714 | No |
| 14 | K -> {N, T} | 3 | 30% | 3/5 = 60.0% | 0.6/0.5 = 1.2000 | No |

Support of the consequents used for lift: N 0.6, T 0.7, R 0.5, K 0.5, {T,K} 0.3, {N,K} 0.4, {N,T} 0.5.

**Rules that meet min support 30% and min confidence 70%: 6** (rules 1, 2, 4, 6, 10, 11). Every rule has support >= 30% because it comes from a frequent itemset.

(Lift is the same in both directions for a pair, because lift = support(A and B) / (support(A) x support(B)) is symmetric.)

## D3

### Q33. mlxtend verification
In the notebook (Part D): `apriori(min_support=0.30)` returns the same 10 frequent itemsets with the same supports; `association_rules` gives the same 14 rules with the same support, confidence and lift; with `min_threshold=0.70` it returns exactly the 6 qualifying rules.

### Q34. Two business actions
Written in the notebook (rule A: {Kuih, Teh Tarik} -> Nasi Lemak, bundling and menu placement; rule B: Nasi Lemak -> Teh Tarik, default drink / cross-sell, no heavy discount). Copy the wording from the notebook cell "D3 (34)" and put it in your own words.

### Q35. High confidence but uninteresting
Written in the notebook cell "D3 (35)": {Kuih, Nasi Lemak} -> Teh Tarik has 75% confidence, but Teh Tarik is already in 70% of all orders, so lift = 0.75/0.70 = 1.07 (almost no association). Lift divides by the consequent's baseline, so it exposes this.
