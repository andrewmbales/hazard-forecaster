# Hazard Forecaster

A hand-steerable discrete-time survival model. Set a baseline annual rate, add
evidence you may only be partly sure of, and read the probability that an event
has occurred by 1, 3, and 6 years.

Single HTML file. No build step, no dependencies, no server. Open it in a browser.

## What it does

Most forecasting tools ask for a binary outcome and give you one number. This one
models the **annual hazard** — the chance the event fires in a given year, given it
hasn't yet — and chains those into a survival curve. All three horizons come from
one model, so they can't contradict each other.

## The two kinds of slider

Variables come in two modes, and the distinction matters more than it looks.

**Uncertain.** The variable is genuinely true or false and you don't know which.
The slider is your confidence. The likelihood ratio is a mixture of the two
likelihoods:

```
LR = [p·a + (1−p)(1−a)] / [p·b + (1−p)(1−b)]

  a = P(variable true | event happens)
  b = P(variable true | event doesn't)
  p = your confidence the variable is true
```

This is not the same as interpolating between LR_true and LR_false. Odds don't mix
linearly, and interpolating overstates the evidence. At p = 0.5 the mixture returns
exactly 1 — complete ignorance about a variable means it tells you nothing, no
matter how diagnostic it would be if you knew its value. Naive interpolation gets
this wrong and quietly shifts your estimate.

The formula is exact rather than approximate, but it carries an assumption about
the variable's marginal prior. See *Where the math comes from* below.

**Graded.** The variable has a magnitude, not a truth value. Contribution to
log-odds is `β·x`, the ordinary logistic-regression form. Note the assumption: this
is linear in log-odds, and real dose-response curves often aren't.

## Drift

Both kinds of variable can move over the horizon. Set where the value is heading
and a half-life, and it approaches that ceiling geometrically:

```
p(k) = c + (p − c) · 2^(−(k−1)/H)
```

`k = 1` returns exactly what you set, so today's reading never changes. Half the
remaining gap closes every `H` years, and the value tends to `c` and stops.

What drifts is the **confidence**, not the likelihood ratio. That distinction is
the whole design. Scaling the log-odds directly is unbounded — a modest growth
factor compounds into false certainty within a decade. Moving `p` toward a
ceiling instead means the evidence saturates at `a/b`: a drifting variable ends up
exactly as diagnostic as you said it was when you set `a` and `b`, and no more.

Leave the ceiling equal to the current value and the variable is static, which is
how every variable starts. Setups saved before drift existed still load and
behave identically.

One caution. Per-variable drift and the year-over-year `trend` dial can model the
same rising risk. If several variables drift upward, `trend` should usually go
back to flat and mean only what your named variables don't already account for.
Otherwise the same phenomenon is in the model twice.

## Chaining

```
odds(k)  = odds_base · trend^(k−1) · ∏ LRᵢ(k)
h(k)     = odds / (1 + odds)
S(t)     = ∏(1 − h(k))  for k = 1..t
P(by t)  = 1 − S(t)
```

The `trend` term lets the baseline hazard rise or fall with time at risk. Assuming
it's flat is usually wrong and is the main thing a plain yes/no classifier throws
away.

## Reading the evidence ledger

Bars show each variable's contribution to the annual log-odds, diverging from a
centre line. Anything hugging the centre is carrying no information regardless of
how important it feels — that's the point of showing it.

If total swing exceeds ~400×, the tool flags it. That almost always means two or
more variables are measuring the same underlying signal. The model assumes
conditional independence, so correlated inputs double-count and produce curves that
are far too confident in the tails.

## Estimating the inputs

With 50+ historical cases where you know the outcome, estimate `a` and `b` from
counts rather than intuition, and add pseudocounts (0.5 or 1 to every cell) so an
empty cell doesn't produce an infinite ratio that vetoes everything else.

With less than that, elicit by hand but stay coarse. Ratios of 1, 2, 5, 10 and
their reciprocals. Distinguishing 3.2 from 3.7 is false precision.

Whatever you do, check that every variable is knowable *before* the outcome
resolves. Anything recorded during or after the event will make a backtest look
brilliant and the live model useless.

## Sharing a setup

"Copy setup" serializes the current model to JSON; "Load a setup" reads it back.
Handy for sending someone your priors and asking whether they'd set them differently.

## Where the math comes from

Nothing here is homemade. Each piece is a standard construction, and it is worth
knowing which literature to argue with when a number looks wrong.

**Discrete-time survival modelling** — the hazard chain `S(t) = ∏(1 − h(k))`.

- Cox, D.R. (1972). "Regression Models and Life-Tables." *Journal of the Royal
  Statistical Society B* 34(2), 187–220. Proportional hazards, including the
  discrete logistic form used here.
- Allison, P.D. (1982). "Discrete-Time Methods for the Analysis of Event
  Histories." *Sociological Methodology* 13, 61–98. The canonical applied
  treatment: one row per case-year, logistic regression on the hazard.
  <https://statisticalhorizons.com/wp-content/uploads/Allison.SM82.pdf>
- Singer, J.D. & Willett, J.B. (1993). "It's About Time: Using Discrete-Time
  Survival Analysis to Study Duration and the Timing of Events." *Journal of
  Educational Statistics* 18(2), 155–195. Baseline-hazard specification and
  time-varying predictors. <https://doi.org/10.3102/10769986018002155>
- Prentice, R.L. & Gloeckler, L.A. (1978). "Regression Analysis of Grouped
  Survival Data with Application to Breast Cancer Data." *Biometrics* 34(1), 57–67.

**Evidence as multiplied likelihood ratios** — the ledger and its additive bars.

- Good, I.J. (1950). *Probability and the Weighing of Evidence.* Weight of
  evidence: log-likelihood-ratios add. That is what the bars are.
- Kass, R.E. & Raftery, A.E. (1995). "Bayes Factors." *Journal of the American
  Statistical Association* 90(430), 773–795.
- Hand, D.J. & Yu, K. (2001). "Idiot's Bayes — Not So Stupid After All?"
  *International Statistical Review* 69(3), 385–398. On why the conditional
  independence assumption survives being wrong more often than it deserves to.

**Uncertain evidence** — the confidence slider.

- Pearl, J. (1988). *Probabilistic Reasoning in Intelligent Systems.* Morgan
  Kaufmann. Virtual evidence: an uncertain observation enters as a likelihood
  ratio rather than as a clamped probability. That is what the slider is.
- Jeffrey, R.C. (1965). *The Logic of Decision.* Probability kinematics — the
  other way to handle uncertain evidence, which fixes the posterior instead and
  is not a fixed multiplier.
- Chan, H. & Darwiche, A. (2005). "On the revision of probabilistic beliefs using
  uncertain evidence." *Artificial Intelligence* 163(1), 67–90. Puts the two
  approaches side by side and shows where they diverge.
  <https://www.sciencedirect.com/science/article/pii/S0004370204001559>
- Ben Mrad, A. et al. (2015). "An explication of uncertain evidence in Bayesian
  networks: likelihood evidence and probabilistic evidence." *Applied
  Intelligence*. <https://doi.org/10.1007/s10489-015-0678-6>

**Time-varying covariates** — drift.

- Fisher, L.D. & Lin, D.Y. (1999). "Time-Dependent Covariates in the Cox
  Proportional-Hazards Regression Model." *Annual Review of Public Health* 20,
  145–157.
- Therneau, T.M. & Grambsch, P.M. (2000). *Modeling Survival Data: Extending the
  Cox Model.* Springer.

### Two things the confidence slider is not

It is not your all-things-considered belief that the variable is true. It is what
the variable's *own* evidence says, before you factor in whether you think the
event is near. Read that way, the mixture formula is exactly Pearl's virtual evidence — the
slider sets the strength of your observation of the variable, `a` and `b` translate
that into evidence about the outcome, and halfway means no information — with no
further assumption needed.

Read the other way ("how sure am I, all things considered?") the same number
would call for Jeffrey's rule instead, and the neutral point would no longer sit
at 50%: it would sit at the model's own prior for the variable, `a·P(H) + b·(1 − P(H))`,
which with the defaults is about 39% against a one-year window and 55% against a
six-year one. The practical difference is around ±10–20% on a variable's ratio.
The more important problem with that reading is that it lets your belief in the
conclusion leak back into the inputs, so the conclusion feeds itself. Grade each
variable on its own evidence.

Nor are `a` and `b` a claim about any particular window. They are a device for
eliciting a hazard ratio: the resulting multiplier is applied to every year's
odds equally, which is the proportional-hazards convention. If it helps to hold a
window in mind while setting them, the six-year horizon is the honest one, since
that is the number people look at.

## Limits

It fits nothing. This is a reasoning instrument for hand-elicited estimates. Once
you have 100+ observed events, fit a discrete-time logistic regression on case-year
rows and bring the coefficients back here for scenario work.
