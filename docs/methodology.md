# Methodology

## Scope

This portfolio extract isolates Module 3 of a team coursework project. It reconstructs the lifestyle trade-off method with new synthetic assumptions and a small, auditable workbook.

## 60-month scenario build

The model begins with synthetic Month-1 values for take-home income, dining out, recreation, public transport, other spending, initial savings, and a five-year target. Each monthly path grows at a separate synthetic rate.

Baseline monthly savings equal income less baseline spending. Selected monthly savings use the chosen dining reduction, recreation reduction, and transport cost. Cumulative savings start from the synthetic initial balance and add each monthly result through Month 60.

## Expenditure-based floors

Dining and recreation cannot be reduced below their illustrated Month-1 spending floors. Both floors grow with the corresponding category rate. This prevents a selected percentage from reducing either category below the modeled minimum.

These values are synthetic and do not reproduce the original project data or establish a recommended living standard.

## Excel Data Tables

The workbook contains two native two-variable What-If Data Tables:

1. Dining-out reduction × recreation reduction
2. Transport cost × dining-out reduction

Each cell reports Month-60 cumulative savings for that combination. The first grid holds the selected transport cost constant. The second holds the selected recreation reduction constant.

## Interpretation

A cell at or above the target is feasible within the tested assumptions. The grid supports a trade-off discussion: the user can compare smaller lifestyle reductions with the resulting savings gap rather than selecting the largest reduction automatically.

## Limitations

- Synthetic inputs only
- Constant monthly growth rates
- Three modeled lifestyle levers
- No taxes, investment returns, debt, emergencies, or irregular income
- No Solver or automatic optimisation
- No claim of real-world financial performance
