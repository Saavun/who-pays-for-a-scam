# Who Pays for a Scam?

## ▶ Live site: [saavun.github.io/who-pays-for-a-scam](https://saavun.github.io/who-pays-for-a-scam/)

**Would UK-style mandatory reimbursement for authorized push payment (APP) scams pay off in the US, and under what assumptions would it fail?**

[Simulator](https://saavun.github.io/who-pays-for-a-scam/#simulator) · [Break-even map](https://saavun.github.io/who-pays-for-a-scam/#breakeven) · [Methodology](https://saavun.github.io/who-pays-for-a-scam/#method)

An independent finance research project by Suvaan Patel comparing the UK, EU, Singapore, Australia, India and the US.

[![Homepage with the question and an interactive payment trace](docs/hero.png)](https://saavun.github.io/who-pays-for-a-scam/)

## Simulator

Change the assumptions and see losses avoided, added costs, refunds and who absorbs what is left. US scenario, not a forecast.

![Simulator with model assumptions and results](docs/simulator.png)

## Where the policy stops paying off

Net benefit across added cost and fraud reduction, with the break-even cells outlined. Inputs are hypothetical.

![Break-even heatmap of net benefit by annual cost and fraud reduction](docs/heatmap.png)

## Features

- Clickable map and side-by-side rules table for six markets, with upcoming rules labeled as upcoming
- Step-through payment path from victim to scammer
- Evidence charts on separate scales, with a CSV download
- Simulator with low, middle and high fraud-reduction stress tests
- Break-even heatmap
- Save up to three scenarios in your browser, or share one as a link
- Six-question refund quiz
- Light and dark themes, reduced-motion support and layouts for phones

## How the model works

```
baseline loss  = number of scams × loss per scam
avoided losses = baseline loss × assumed fraud reduction
net benefit    = avoided losses − added costs
break-even     = added costs ÷ baseline loss
```

Example with hypothetical inputs: 10,000 scams × $2,000 = $20m. A 15% reduction avoids $3m. With $2m of added costs, net benefit is $1m and break-even is 10%.

## Data-integrity rules

1. Factual claims link to official sources.
2. A figure that could not be verified is marked "to be verified", never filled in.
3. A refund moves a loss. It is not counted as a social benefit.
4. Every US result is a scenario, not a forecast.
5. Loss figures with different definitions are not ranked against each other.
6. No bank or network logos, and no sign-in or financial account details.

## Limits

One representative loss size hides large losses and cap effects. Prevention is held fixed across refund splits. The UK evidence comes from different payment rails and rules, so it may not carry over to the US. See the [methodology](https://saavun.github.io/who-pays-for-a-scam/#method) for the rest.

## Tech notes

- A single self-contained `index.html`, served by GitHub Pages
- Plain JavaScript, HTML and CSS with no framework
- SVG graphics and native browser animation
- Map geometry from World Atlas (Natural Earth)
- Saved scenarios stay in the browser; a share link contains only model inputs

To run it locally, download `index.html` and open it in a browser.

## AI use

AI assisted with finding source materials, drafting and building the site, and checking the model's calculations. No bank, regulator, payment network or partner sponsors this project.
