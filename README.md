# ECO346 Assignment 4

- **Name:** Uswah Zahid
- **Reg No:** FA24-BED-076
- **Course:** Data Visualization Techniques for Economists (ECO346)
- **Section:** B
- **Language:** Python (Google Colab)
- **Focus district:** Karachi Central (dist_code 307), row 76 of pslm2019_district_codes.csv

A household receives foreign remittances if `hh_inc_remit_for > 0`. Households with a missing value are left out of every share. Shares are survey-weighted (`hhweight`).

---

## Question 1: District shares and the join

**Q1.1** The weighted share of households receiving foreign remittances and the number of households in the file were computed for each of the 126 PSLM districts.

**Q1.2** After joining the results to the district map on `dist_code`:

- Map units in the map file: **133**
- Map units that receive a value: **126**
- Districts with fewer than 50 households: **7**
- Districts with a share of exactly zero: **43**

---

## Question 2: When quantiles break down

**Q2.1** The quantile breaks were 0.0000, 0.0000, 0.0077, 0.0362, 0.0957 and 0.3768. Out of 126 districts, 43 (34%) have an exact zero share. Since both the 0% and 20% breaks are zero, the first class has no values in it. This creates duplicate breakpoints, which pandas does not allow, and results in the error "Bin edges must be unique".

**Q2.2** Two maps side by side with the same palette: my own classification (zero as its own class) and Fisher-Jenks with 5 classes. Areas without data are gray and labeled "Not surveyed"; districts with fewer than 50 households are marked with a black dot. Projection: Asia South Albers Equal Area Conic.

![Own classification and Fisher-Jenks](figures/fig1_classification_maps.svg)

Break values (shares; multiply by 100 for %):

| Class | Own classification | Fisher-Jenks (upper limit) |
|---|---|---|
| 1 | exactly 0 | 0.0275 |
| 2 | above 0 to 0.0198 | 0.0839 |
| 3 | 0.0198 to 0.0526 | 0.1584 |
| 4 | 0.0526 to 0.1180 | 0.2589 |
| 5 | 0.1180 to 0.3768 | 0.3768 |

Class sizes: own 43 / 21 / 21 / 20 / 21; Fisher-Jenks 71 / 28 / 16 / 6 / 5.

**Q2.3** In my classification, the first class contains exactly the 43 districts with zero shares, while the remaining four classes contain 21, 21, 20 and 21 districts. Fisher–Jenks puts 71 districts (56%) in its first class, mixing zero values with low positive shares, and its top two classes contain only 6 and 5 districts. Although Fisher–Jenks reduces variation within classes, I prefer my method because it keeps zero districts separate and spreads the other districts evenly.

---

## Question 3: Province against district

**Q3.1** Weighted provincial shares from the household file (Islamabad grouped with Punjab):

| Province | Share |
|---|---|
| Khyber Pakhtunkhwa | 12.7% |
| Punjab (incl. Islamabad) | 5.6% |
| Sindh | 0.3% |
| Balochistan | 0.4% |

**Q3.2** Province map beside the district map on one common color scale:

![Province and district maps](figures/fig2_province_vs_district.svg)

**Q3.3** Provincial averages do not always show the actual situation of individual districts. For example, Gujrat has a share of 29.1% (255 households), while Punjab's average is only 5.6%. Similarly, Hangu has 37.7% (87 households), compared to KP's 12.7%. Lakki Marwat is also much lower at 1.8% against KP's 12.7%. A province-level map uses one colour for each province, so these important differences between districts become hidden.

---

## Question 4: Focus district (Karachi Central)

**Q4.1**
- Share: **0.71%**
- Number of households in the file: **321** (318 with a valid remittance value, used in the share)
- Fisher-Jenks class: **1** (1 = lowest)

**Q4.2** Karachi Central has a share of 0.71%, so it is not zero. Of 318 households with valid values, only 2 reported receiving foreign remittances. Fisher–Jenks places it in the same first class as zero-share districts, while my classification puts it in class 2. Its 95% confidence interval is approximately 0.2% to 2.4%. A zero share would not prove that no household receives remittances; it would only mean none were reported in the sample.

---

## Question 5: Critique and redesign

Three weaknesses of the Fisher-Jenks map:

1. **Classification:** 71 out of 126 districts (56%) fall in the first class, making zero and low positive shares look the same.
2. **Sample size:** Seven districts have fewer than 50 households. The map gives all districts the same level of visual certainty, even though some results are based on very few households. Karachi Central, for example, has only 2 households receiving remittances.
3. **Geographical representation:** Large rural districts take up more space on the map, while smaller urban districts like Karachi Central are difficult to notice.

Redesign: each district's share with its 95% confidence interval, sorted from lowest to highest, with small-sample districts marked and Karachi Central labeled.

![Shares with confidence intervals](figures/fig3_share_with_intervals.svg)

My redesigned figure shows each district's share with its 95% confidence interval, marks districts with small samples, and labels Karachi Central. It shows what the map hides: how uncertain each share is. Many districts from different Fisher–Jenks classes have overlapping intervals, so the sharp class boundaries are not reliable, and even zero-share districts have upper limits between about 1.5% and 13%. It gives up geography, so regional patterns and district locations are harder to see. The intervals are approximate Wilson intervals and ignore the survey design.
