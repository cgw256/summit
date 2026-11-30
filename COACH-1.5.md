# Forge 1.5 coaching engine

## Daily coaching
Forge ranks signals from all enabled domains and surfaces the highest-priority recommendation:
- Recovery: sleep/restfulness versus rolling 28-day personal baseline
- Fitness: recent 7-day load versus 28-day weekly-load baseline
- Fuel: planned versus actual status, calories, protein, carbohydrate, and locked target
- Hydration: time-of-day pace against personal daily goal
- Body: 7-day morning-weight rate, weight objective, and goal proximity
- VO2max: same-environment trend only (for example, Flagstaff compared with Flagstaff)
- Race: active race timing and altitude context

Each signal has high, medium, or low confidence. Full Forge Review shows all ranked signals and their evidence.

## Maintenance estimate
Uses 14-, 21-, 28-, and 35-day windows. Each valid window needs calorie coverage and morning weights. The model estimates intake minus weight-change energy equivalent and reports an uncertainty range and confidence.

## Weekly review
Recommendations are limited to +100 / +150 / +200, Hold, or -100 / -150 / -200. Inputs include:
- macro coverage and adherence
- two comparable 7-day morning-weight averages
- maintenance estimate
- sleep versus baseline
- race within 21 days
- objective and goal-weight status

Targets never change without Accept / Hold / Choose.

## Override learning
After at least three manual overrides with consistent 100-200 kcal changes, Forge uses the average preferred step rounded to 50 kcal.

## Fuel status
Each import can now be marked Planned or Actual / completed. A planned day below target is advisory, not treated as a completed-day warning.
