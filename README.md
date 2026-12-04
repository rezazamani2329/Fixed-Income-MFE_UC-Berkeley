# Fixed Income: Term Structure and Interest-Rate Derivatives

Written reports for UC Berkeley MFE **230I Fixed Income Markets**. The course covers bond pricing, the yield curve, term-structure modelling and derivatives on interest rates, the foundation for the mortgage and structured-credit work in [mortgage-lockin-duration-risk-model](https://github.com/rezazamani2329/mortgage-lockin-duration-risk-model).

## Reports

| File | Pages |
|---|---|
| [MFE230I (2).pdf](MFE230I%20(2).pdf) | 54 |
| [MFE230I (3).pdf](MFE230I%20(3).pdf) | 15 |
| [MFE230I (4).pdf](MFE230I%20(4).pdf) | 9 |
| [MFE230I (5).pdf](MFE230I%20(5).pdf) | 54 |

The reports were typeset in LaTeX.

## Topics

| Area | Topics |
|---|---|
| Bond math | Prices, yields, spot and forward rates, duration and convexity |
| Yield curve | Bootstrapping the term structure, curve fitting, principal components of yield changes |
| Short-rate models | Vasicek, Cox–Ingersoll–Ross, Ho–Lee and Hull–White; interest-rate trees and calibration |
| Interest-rate derivatives | Forwards, futures and swaps; caps, floors and swaptions |
| Risk | Hedging interest-rate risk, key-rate durations, scenario analysis |

## How the pieces fit

```mermaid
flowchart LR
    P["Bond prices"] --> Y["Spot and forward curve"]
    Y --> M["Short-rate model<br/>Vasicek, CIR, Ho–Lee, Hull–White"]
    M --> T["Calibrated interest-rate tree"]
    T --> D["Price derivatives<br/>caps, floors, swaptions, MBS"]
    Y --> R["Risk: duration, convexity, key rates"]
```

## Key relations

- **Bond price from spot rates:** $P = \sum_{t} c_t\, e^{-r(t)\,t}$
- **Forward rate:** $f(t_1, t_2) = \dfrac{r(t_2)\,t_2 - r(t_1)\,t_1}{t_2 - t_1}$
- **Hull–White short rate:** $dr_t = \big(\theta(t) - a\,r_t\big)\,dt + \sigma\, dW_t$

---
Reza Zamani · [Website](https://rezazamani2329.github.io/) · [GitHub](https://github.com/rezazamani2329)
