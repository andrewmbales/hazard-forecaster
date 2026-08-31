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

**Graded.** The variable has a magnitude, not a truth value. Contribution to
log-odds is `β·x`, the ordinary logistic-regression form. Note the assumption: this
is linear in log-odds, and real dose-response curves often aren't.

## Chaining

```
odds(k)  = odds_base · trend^(k−1) · ∏ LR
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

## Limits

It fits nothing. This is a reasoning instrument for hand-elicited estimates. Once
you have 100+ observed events, fit a discrete-time logistic regression on case-year
rows and bring the coefficients back here for scenario work.
