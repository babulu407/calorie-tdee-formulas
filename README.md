# Calorie, BMR, TDEE & Protein Reference Formulas

A concise, peer-reviewed mathematical reference for calculating resting Basal Metabolic Rate (BMR), Total Daily Energy Expenditure (TDEE), and daily protein targets.

> **Interactive Web Calculators:** Try all 21 free, zero-signup, client-side calculators (including restaurant meal builders for Chipotle, Starbucks, and McDonald's) at **[CalorieCalculate.net](https://caloriecalculate.net)**.

---

## 1. Mifflin-St Jeor Equation (1990) — Resting BMR

The Academy of Nutrition and Dietetics cites Mifflin-St Jeor as the most reliable predictive equation for non-obese and obese adults when body fat percentage is unknown.

- **Men:** `BMR = (10 × weight_kg) + (6.25 × height_cm) − (5 × age_years) + 5`
- **Women:** `BMR = (10 × weight_kg) + (6.25 × height_cm) − (5 × age_years) − 161`

Interactive tool: [Calorie Calculator](https://caloriecalculate.net/) · [BMR Calculator](https://caloriecalculate.net/bmr-calculator)

---

## 2. Katch-McArdle Equation (Lean Body Mass)

When body fat percentage is known (e.g., via DEXA or DoD circumference tape test), Katch-McArdle adjusts directly for Lean Body Mass (`LBM`):

- `LBM_kg = weight_kg × (1 − body_fat_pct / 100)`
- `BMR = 370 + (21.6 × LBM_kg)`

---

## 3. TDEE Activity Multipliers

| Activity Tier | Multiplier | Typical Weekly Movement |
| :--- | :---: | :--- |
| Sedentary | `1.20` | Desk job, < 4,000 steps/day, little formal exercise |
| Lightly Active | `1.375` | Desk job + 1–3 workouts/week or 6,000–7,500 steps/day |
| Moderately Active | `1.55` | 3–5 structured workouts/week + 8,000+ steps/day |
| Very Active | `1.725` | 6–7 intense sessions/week or physical job |
| Athlete | `1.90` | Twice-daily training or heavy manual labor + training |

Interactive tool: [TDEE & Maintenance Calorie Calculator](https://caloriecalculate.net/tdee-calculator)

---

## 4. Evidence-Based Daily Protein Ranges (ISSN)

| Goal | g / kg | g / lb |
| :--- | :---: | :--- |
| USDA Minimum (Sedentary RDA) | `0.8` | `0.36` |
| Active Maintenance | `1.2 – 1.6` | `0.55 – 0.73` |
| Muscle Hypertrophy | `1.6 – 2.2` | `0.73 – 1.00` |
| Fat Loss (Calorie Deficit) | `1.8 – 2.4` | `0.82 – 1.09` |

Interactive tool: [Daily Protein Intake Calculator](https://caloriecalculate.net/protein-calculator)

---

## Live Tool Suite

All calculations run 100% locally in the browser with no account required:
- [CalorieCalculate.net](https://caloriecalculate.net) — Daily Calorie, TDEE, Macro, Protein, Body Fat, and Restaurant Nutrition Calculators.
