# Developing models with calibrated measures

## Outline

...

1. Training data
2. Annotators
3. Training
4. Evals (maybe TBH this should go first, as it's always good to measure what good looks like first)

## What is calibration?

When we make predictions about the future, we often state that something might happen with some percentage probability. Calibration is the task of making sure that when we give a percentage probability of an event, it does tend to happen with that percentage.

### Predicting the weather

Consider the example of predicting the weather. If we see that the chance of rain is 90%, we would likely expect there to be rain. If we see that the chance of rain is 50%, we would likely expect it to be a 50/50 coin toss chance that it will rain.

What we can ask then is "whenever our weather prediction model predicts that the chance of rain is 50%, does it in fact rain 50% of the time?". Consider two possible scenarios:

- **Scenario 1**: Whenever the model predicts that the chance of rain is 50%, it does indeed rain 50% of the time.
- **Scenario 2**: Whenever the model predicts that the chance of rain is 50%, it only rains 10% of the time.

When we look at the weather report, we expect the first scenario to be true. If the latter scenario were true, then if we see a 50% chance of rain, we would likely begin to downplay it, knowing that whenever the weather report predicts a 50% chance of rain, it only rains 10% of the time. We would say that first scenario is **well-calibrated**, while the second scenario is **poorly-calibrated**.

*Caveat: this is just an illustrative example. Weather predictions are in fact very well calibrated!*

## What role calibration plays in machine learning

The purpose of building machine learning models is to predict some value. This might be the weather tomorrow, the change in a stock price, or what the next token in a text is (which is what LLMs do).

However, ...

### Deep dive: modeling uncertainty in LLMs

Consider an LLM. An LLM is a next-token predictor. For example, given "The capital of France is" into an LLM, we would want it to predict "Paris". How does it go about this?

1. The string "The capital of France is" is transformed into an embedding.
2. Through a series of transformer and MLP layers, it gets transformed into a hidden representation $h$.
3. This hidden representation is then projected onto an unembedding matrix, which takes as input the hidden representation $h$ and projects it against a vocabulary $V$ of possible tokens. This creates our *logits*, where each possible token (with dimensionality $|V|$) is weighted by the hidden representation $h$.
4. These logits are then turned into a probability distribution by passing them into a softmax function.
5. ...

Caveats:

- Being a next-token predictor has been historically used as a slight against LLM intelligence. But I challenge you, predicting the next token consistently is quite hard, and requires a comprehensive representation of the world that some may call intelligence!

Softmaxing across possible states... If we look at the cost function for an LLM:

...


The training of LLMs pushes them to assign probability mass to outcomes. (LLMs want certainty, but some tasks are inherently uncertain).

Some work (e.g., ...) considers using the probabilities...

(Show that LLMs are often bad at calibrating their own probabilities - there's a few papers on this)

This leaves some open questions around calibrating LLM responses:

...

## How do we measure calibration?

There are a few common metrics used for measuring how ...

- Cohen's kappa
- Fleiss' kappa
- IRR

More advanced techniques

- xRR
- kRR

Measuring calibration:

- ECE
- Brier score

Training:

I think good to discuss as the evolution of 3 concepts:

1. RLHF
2. RLVR
3. RLCR

An end-to-end worked out example:

...
