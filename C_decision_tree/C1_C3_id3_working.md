# Part C1-C3: ID3 by hand (draft working, rewrite in your own words)

Table C1: 14 applications, 8 Approved = Yes, 6 Approved = No. Log base 2. Intermediate values are carried at full precision (shown to 5 decimal places so the lines can be followed); **only the final answers (entropies and gains) are rounded to 4 decimal places**.

Formulas: Entropy(S) = - sum p log2 p;  Gain(S, A) = Entropy(S) - sum (|S_v| / |S|) Entropy(S_v).

---

## C1. Root node

### Q25. Entropy of Approved

Entropy(Approved) = (8/14) log2(14/8) + (6/14) log2(14/6)

= (8/14)(0.80735) + (6/14)(1.22239) = 0.46135 + 0.52388 = 0.98523, so **0.9852**

### Q26. Information gain of each attribute

**Income**

- High (5 records: 3 Yes, 2 No): E = (3/5)(0.73697) + (2/5)(1.32193) = 0.44218 + 0.52877 = 0.97095, so **0.9710**
- Medium (5 records: 4 Yes, 1 No): E = (4/5)(0.32193) + (1/5)(2.32193) = 0.25754 + 0.46439 = 0.72193, so **0.7219**
- Low (4 records: 1 Yes, 3 No): E = (1/4)(2.00000) + (3/4)(0.41504) = 0.50000 + 0.31128 = 0.81128, so **0.8113**
- Weighted entropy = (5/14)(0.97095) + (5/14)(0.72193) + (4/14)(0.81128) = 0.34677 + 0.25783 + 0.23179 = 0.83639
- Gain(Income) = 0.98523 - 0.83639 = 0.14883, so **0.1488**

**Employment**

- Salaried (8 records: 6 Yes, 2 No): E = (6/8)(0.41504) + (2/8)(2.00000) = 0.31128 + 0.50000 = 0.81128, so **0.8113**
- Self-employed (6 records: 2 Yes, 4 No): E = (2/6)(1.58496) + (4/6)(0.58496) = 0.52832 + 0.38998 = 0.91830, so **0.9183**
- Weighted entropy = (8/14)(0.81128) + (6/14)(0.91830) = 0.46359 + 0.39356 = 0.85714
- Gain(Employment) = 0.98523 - 0.85714 = 0.12809, so **0.1281**

**Credit History**

- Good (8 records: 7 Yes, 1 No): E = (7/8)(0.19265) + (1/8)(3.00000) = 0.16856 + 0.37500 = 0.54356, so **0.5436**
- Poor (6 records: 1 Yes, 5 No): E = (1/6)(2.58496) + (5/6)(0.26303) = 0.43083 + 0.21920 = 0.65002, so **0.6500**
- Weighted entropy = (8/14)(0.54356) + (6/14)(0.65002) = 0.31061 + 0.27858 = 0.58919
- Gain(Credit History) = 0.98523 - 0.58919 = 0.39604, so **0.3960**

**Collateral**

- Yes (5 records: 4 Yes, 1 No): E = (4/5)(0.32193) + (1/5)(2.32193) = 0.25754 + 0.46439 = 0.72193, so **0.7219**
- No (9 records: 4 Yes, 5 No): E = (4/9)(1.16993) + (5/9)(0.84800) = 0.51997 + 0.47111 = 0.99108, so **0.9911**
- Weighted entropy = (5/14)(0.72193) + (9/14)(0.99108) = 0.25783 + 0.63712 = 0.89495
- Gain(Collateral) = 0.98523 - 0.89495 = 0.09028, so **0.0903**

Gains: Income 0.1488, Employment 0.1281, Credit History 0.3960, Collateral 0.0903. Highest gain: **Credit History**.

### Q27. Root node

**Credit History** has the highest gain (0.3960 against 0.1488, 0.1281 and 0.0903), so it removes the most uncertainty about Approved and becomes the root. Branches: Good (IDs 1, 3, 4, 5, 7, 10, 11, 14) and Poor (IDs 2, 6, 8, 9, 12, 13).

---

## C2. Complete the tree

Attributes left after the root: Income, Employment, Collateral (Table C1 order).

### Branch Credit History = Good

Entropy of this node (8 records: 7 Yes, 1 No) = (7/8)(0.19265) + (1/8)(3.00000) = 0.16856 + 0.37500 = 0.54356, so **0.5436**

**Income**

- High (3 records: 3 Yes, 0 No): pure node = 0
- Medium (3 records: 3 Yes, 0 No): pure node = 0
- Low (2 records: 1 Yes, 1 No): E = (1/2)(1.00000) + (1/2)(1.00000) = 0.50000 + 0.50000 = 1.00000, so **1.0000**
- Weighted entropy = (3/8)(0.00000) + (3/8)(0.00000) + (2/8)(1.00000) = 0.00000 + 0.00000 + 0.25000 = 0.25000
- Gain(Income) = 0.54356 - 0.25000 = 0.29356, so **0.2936**

**Employment**

- Salaried (5 records: 5 Yes, 0 No): pure node = 0
- Self-employed (3 records: 2 Yes, 1 No): E = (2/3)(0.58496) + (1/3)(1.58496) = 0.38998 + 0.52832 = 0.91830, so **0.9183**
- Weighted entropy = (5/8)(0.00000) + (3/8)(0.91830) = 0.00000 + 0.34436 = 0.34436
- Gain(Employment) = 0.54356 - 0.34436 = 0.19920, so **0.1992**

**Collateral**

- Yes (3 records: 3 Yes, 0 No): pure node = 0
- No (5 records: 4 Yes, 1 No): E = (4/5)(0.32193) + (1/5)(2.32193) = 0.25754 + 0.46439 = 0.72193, so **0.7219**
- Weighted entropy = (3/8)(0.00000) + (5/8)(0.72193) = 0.00000 + 0.45121 = 0.45121
- Gain(Collateral) = 0.54356 - 0.45121 = 0.09236, so **0.0924**

Gains: Income 0.2936, Employment 0.1992, Collateral 0.0924. Highest gain: **Income**.

- Income = High (IDs 1, 7, 10): all Yes, pure leaf **Yes**.
- Income = Medium (IDs 3, 11, 14): all Yes, pure leaf **Yes**.
- Income = Low (IDs 4, 5): 1 Yes, 1 No, split again.

### Node Good, Income = Low (IDs 4, 5); attributes left: Employment, Collateral

Entropy of this node (2 records: 1 Yes, 1 No) = (1/2)(1.00000) + (1/2)(1.00000) = 0.50000 + 0.50000 = 1.00000, so **1.0000**

**Employment**

- Salaried (1 record: 1 Yes, 0 No): pure node = 0
- Self-employed (1 record: 0 Yes, 1 No): pure node = 0
- Weighted entropy = (1/2)(0.00000) + (1/2)(0.00000) = 0.00000 + 0.00000 = 0.00000
- Gain(Employment) = 1.00000 - 0.00000 = 1.00000, so **1.0000**

**Collateral**

- Yes (1 record: 1 Yes, 0 No): pure node = 0
- No (1 record: 0 Yes, 1 No): pure node = 0
- Weighted entropy = (1/2)(0.00000) + (1/2)(0.00000) = 0.00000 + 0.00000 = 0.00000
- Gain(Collateral) = 1.00000 - 0.00000 = 1.00000, so **1.0000**

Gains: Employment 1.0000, Collateral 1.0000. **Tie** between Employment and Collateral; Employment appears first in Table C1, so split on **Employment**.

- Employment = Salaried (ID 5): **Yes**.
- Employment = Self-employed (ID 4): **No**.

### Branch Credit History = Poor

Entropy of this node (6 records: 1 Yes, 5 No) = (1/6)(2.58496) + (5/6)(0.26303) = 0.43083 + 0.21920 = 0.65002, so **0.6500**

**Income**

- High (2 records: 0 Yes, 2 No): pure node = 0
- Medium (2 records: 1 Yes, 1 No): E = (1/2)(1.00000) + (1/2)(1.00000) = 0.50000 + 0.50000 = 1.00000, so **1.0000**
- Low (2 records: 0 Yes, 2 No): pure node = 0
- Weighted entropy = (2/6)(0.00000) + (2/6)(1.00000) + (2/6)(0.00000) = 0.00000 + 0.33333 + 0.00000 = 0.33333
- Gain(Income) = 0.65002 - 0.33333 = 0.31669, so **0.3167**

**Employment**

- Salaried (3 records: 1 Yes, 2 No): E = (1/3)(1.58496) + (2/3)(0.58496) = 0.52832 + 0.38998 = 0.91830, so **0.9183**
- Self-employed (3 records: 0 Yes, 3 No): pure node = 0
- Weighted entropy = (3/6)(0.91830) + (3/6)(0.00000) = 0.45915 + 0.00000 = 0.45915
- Gain(Employment) = 0.65002 - 0.45915 = 0.19087, so **0.1909**

**Collateral**

- Yes (2 records: 1 Yes, 1 No): E = (1/2)(1.00000) + (1/2)(1.00000) = 0.50000 + 0.50000 = 1.00000, so **1.0000**
- No (4 records: 0 Yes, 4 No): pure node = 0
- Weighted entropy = (2/6)(1.00000) + (4/6)(0.00000) = 0.33333 + 0.00000 = 0.33333
- Gain(Collateral) = 0.65002 - 0.33333 = 0.31669, so **0.3167**

Gains: Income 0.3167, Employment 0.1909, Collateral 0.3167. **Tie** between Income and Collateral; Income appears first in Table C1, so split on **Income**.

- Income = High (IDs 2, 13): all No, pure leaf **No**.
- Income = Low (IDs 9, 12): all No, pure leaf **No**.
- Income = Medium (IDs 6, 8): 1 Yes, 1 No, split again.

### Node Poor, Income = Medium (IDs 6, 8); attributes left: Employment, Collateral

Entropy of this node (2 records: 1 Yes, 1 No) = (1/2)(1.00000) + (1/2)(1.00000) = 0.50000 + 0.50000 = 1.00000, so **1.0000**

**Employment**

- Salaried (1 record: 1 Yes, 0 No): pure node = 0
- Self-employed (1 record: 0 Yes, 1 No): pure node = 0
- Weighted entropy = (1/2)(0.00000) + (1/2)(0.00000) = 0.00000 + 0.00000 = 0.00000
- Gain(Employment) = 1.00000 - 0.00000 = 1.00000, so **1.0000**

**Collateral**

- Yes (1 record: 1 Yes, 0 No): pure node = 0
- No (1 record: 0 Yes, 1 No): pure node = 0
- Weighted entropy = (1/2)(0.00000) + (1/2)(0.00000) = 0.00000 + 0.00000 = 0.00000
- Gain(Collateral) = 1.00000 - 0.00000 = 1.00000, so **1.0000**

Gains: Employment 1.0000, Collateral 1.0000. **Tie** between Employment and Collateral; Employment appears first in Table C1, so split on **Employment**.

- Employment = Salaried (ID 8): **Yes**.
- Employment = Self-employed (ID 6): **No**.

All 8 leaves are pure, so the recursion stops. (Collateral never appears in the tree.)

---

## C3. Tree, rules and predictions

### Q28. Final tree: see `id3_tree.drawio` / `id3_tree_preview.png`

Open the `.drawio` file in draw.io, check/adjust it and export your own PNG for the report.

```
Credit History?
|-- Good -> Income?
|     |-- High   -> Yes
|     |-- Medium -> Yes
|     `-- Low    -> Employment?
|           |-- Salaried      -> Yes
|           `-- Self-employed -> No
`-- Poor -> Income?
      |-- High   -> No
      |-- Medium -> Employment?
      |     |-- Salaried      -> Yes
      |     `-- Self-employed -> No
      `-- Low    -> No
```

### IF-THEN rules (8 rules, one per leaf)

1. IF Credit History = Good AND Income = High THEN Approved = Yes
2. IF Credit History = Good AND Income = Medium THEN Approved = Yes
3. IF Credit History = Good AND Income = Low AND Employment = Salaried THEN Approved = Yes
4. IF Credit History = Good AND Income = Low AND Employment = Self-employed THEN Approved = No
5. IF Credit History = Poor AND Income = High THEN Approved = No
6. IF Credit History = Poor AND Income = Medium AND Employment = Salaried THEN Approved = Yes
7. IF Credit History = Poor AND Income = Medium AND Employment = Self-employed THEN Approved = No
8. IF Credit History = Poor AND Income = Low THEN Approved = No

### Q29. Classification

- **Applicant P** (Medium, Self-employed, Good, No): Credit History = Good -> Income = Medium -> **Approved = Yes** (rule 2).
- **Applicant Q** (Low, Self-employed, Poor, Yes): Credit History = Poor -> Income = Low -> **Approved = No** (rule 8).
