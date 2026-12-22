<p align="center">
  <img src="outputs/banner_image.png" alt="HarbourFresh_banner" width="100%">
</p>

# HarbourFresh Food: A Tale of Production & Packaging-Investment Optimization

> ## What should a fresh-meal producer make each week, taking into consideration uncertain demand, and should it invest in more packaging capacity, when the highest expected profit is not the lowest-risk choice?

> #### Tools Used: Excel · Solver (Simplex Linear Programming, Mixed Integer Linear Programming) · Monte Carlo simulation · Decision analysis · Payoff Table & Decision Tree

---

## 1. Business problem

HarbourFresh is a fictional Auckland producer of three ready-to-eat meals: chicken rice bowls, vegetarian pasta bowls and premium salmon bowls. Meals expire weekly, demand and ingredient costs fluctuate, and labour (350 hrs/week) and packaging (130 hrs/week) are limited.

**Decisions to make:**
1. How many of each meal to produce every week.
2. Whether to upgrade the packaging line, buy a second machine, or do nothing.

## 2. Approach

| Step | Method | Output |
|---|---|---|
| 1. Baseline | Data cleaning, weekly profit model, what-if analysis, discrete demand scenarios | Profit baseline and key sensitivities |
| 2. Optimization | Linear programming, then integrated mixed-integer model LP (25-meal batches), expansion as binary choice | Best weekly plan and 52-week payoff |
| 3. Risk | Monte Carlo simulation (5,000 weeks, common random numbers), dependence test | Profit spread, downside risk, plan comparison |
| 4. Investment | Payoff table, maximax/maximin/minimax regret / EMV, EVPI, decision tree | Expansion recommendation |

## 3. Key findings

- **Packaging, not labour, is the bottleneck.** Packaging shadow price is about NZD 143 per extra hour.
- **Paper profit vs. expected profit.** The optimized plan earns about NZD 18.5k/week on paper, but only about NZD 15.5k/week once demand and cost uncertainty are simulated.
- **Best plan: 1,000 chicken / 850 vegetarian / 500 salmon.** It matches the optimized plan's expected profit with lower weekly variability (SD NZD 2,428 vs 2,544).
- **A second machine is never worth it.** It earns NZD 45,000 less than the upgrade in every demand state.
- **Upgrading depends on high demand lasting.** It has the highest expected 52-week payoff (NZD 925,497) but also the highest risk.

<p align="center">
  <img src="outputs/What-if_Analysis.png" alt="Decision tree with payoff" width="48%">
  <img src="outputs/Decision_Tree.png" alt="Decision tree with payoff" width="48%">
</p>

## 4. Recommendation

1. Produce the 1,000 / 850 / 500 plan weekly and budget for about NZD 15.5k profit per week.
2. Reject the second machine.
3. Upgrade only if a four-week review shows demand holding at high-state levels. This staged approach lifts expected payoff to NZD 944,227.

## 5. Assumptions & limitations

- Product demands are independent (a shared demand shock would raise risk).
- Equipment breakdown costs are excluded because they are not specified.
- No discounting or salvage value; demand state persists for 52 weeks in the payoff model.
- All data is synthetic.

## 6. Repository structure

```
├── workbook/      # Excel model (inputs, formulas, Solver setups, simulation, net payoffs)
├── report/        # One-page executive summary & full  report (PDF)
├── outputs/       # Charts: what-if, decision tree, Expected Payoff vs Demand
└── README.md
```

---
>Please take consent from the author before reusing this.

>**Author:** Tahsin Taher · [LinkedIn](https://www.linkedin.com/in/tahsintaher)
