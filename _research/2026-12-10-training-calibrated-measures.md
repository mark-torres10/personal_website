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

The purpose of building machine learning models is to predict some value. This might be the weather tomorrow, the change in a stock price, or a medical diagnosis.

However, any prediction will have some degree of uncertainty. Calibration gives us a language for quantifying if the stated uncertainty of a prediction really matches how likely that prediction is to be true in practice.

We might, for example, have a machine learning model that predicts if someone has cancer, but we would also want to know what percent probability the model assigns to the person having cancer, so that we can proceed accordingly. For a context like this, we would want the stated probability to be well-calibrated, so that whenever a model predicts that someone has a 20% chance of cancer, then 20% of the time they do truly have cancer.

### Deep dive: uncertainty in LLMs

To better illustrate the role of calibration in seeing how well machine learning models can properly report probabilities and uncertainties, let's do a deep-dive into LLMs.

#### LLM pretraining

An LLM is a next-token predictor. For example, given "The capital of France is" into an LLM, we would want it to predict "Paris". How is a model trained to do this?

1. The string "The capital of France is" is transformed into an embedding.
2. Through a series of transformer and MLP layers, it gets transformed into a hidden representation $h$.
3. This hidden representation is then projected onto an unembedding matrix, which takes as input the hidden representation $h$ and projects it against a vocabulary $V$ of possible tokens. This creates our *logits*, where each possible token (with dimensionality $|V|$) is weighted by the hidden representation $h$.
4. These logits are then turned into a probability distribution by passing them into a softmax function.
5. When we're just using ChatGPT ourselves and asking this question (aka *inference*), the model generally gives us whatever next token was most likely. We can modify this with the temperature parameter, which just weights the logits, before softmaxing, to more evenly distribute mass and make less likely tokens more likely to be sampled.
6. When we're actually building an LLM (aka *training*), we use a loss function (typically something like the negative log-likelihood of the correct token).
7. We then run backpropagation to update the weights in response to the gradient of the loss function.

The softmax function converts each token into a probability. In theory, every token might possibly come next, but part of the goal of LLM training is to push probability mass such that likely tokens get a noticeably higher probability assigned to them.

$$p_i = \frac{\exp^{z_i}}{\sum_{j=1}^{|V|} \exp^{z_j}}$$

For example, in our example, "The capital of France is", we may have the following table:

| Token | Logit | Exponentiated | Probability |
| --- | ---: | ---: | ---: |
| Paris | 2 | 7.389 | 66.52% |
| London | 1 | 2.718 | 24.47% |
| Rome | 0 | 1.000 | 9.00% |

We would want an LLM that pushes the logit value of the "Paris" token to be so high that the probability that it samples Paris is as close to 100% as possible, as this is a provably true fact.

Errata:

- Being a next-token predictor has been historically used as a slight against LLM intelligence. But I challenge you, predicting the next token consistently is quite hard, and requires a comprehensive representation of the world that some may call intelligence!
- The loss function cares solely about the probability of the correct token, rather than any probability assigned to other tokens. However, during training, this objective ends up making incorrect tokens unlikely, as they'll receive a stronger downward gradient on their logits.

#### How does a model learn predictions with multiple possible outcomes?

We've now reviewed how LLMs are pretrained. We see that when there's a single provably right answer, LLMs are well-trained to predict that right answer (this is part of the reason why LLMs excel at verifiable tasks). However, let's now consider the case of LLMs being trained for outcomes that don't necessarily have one right answer.

Consider the sentence "I would like to drink". There is no one right answer here.

Let's say that in our training data, we have 100 instances of the phrase "I would like to drink...", with these as the next tokens:

| Next token | Occurrences | Empirical probability |
| --- | ---: | ---: |
| Water | 50 | 0.50 |
| Coffee | 30 | 0.30 |
| Tea | 15 | 0.15 |
| Juice | 5 | 0.05 |

Let's say that the model initially has a uniform distribution, with all logits set to zero for these tokens (and let's assume the vocabulary only contains these tokens): $$z=[0,0,0,0]$$

If we sample and apply softmax on this distribution, we get that all tokens are equally possible.

$$p=[0.25, 0.25, 0.25, 0.25]$$

Whenever the phrase is "I would like to drink...water", gradient descent will nudge the weights so that the following probability distribution will slightly favor water. This might look something like:

$$p=[0.28, 0.24, 0.24, 0.24]$$

However, let's say that the next phrase is "I would like to drink...coffee". In this case, gradient descent will nudge the weights to more strongly upweight the "coffee" token, so that our resulting probability distribution might look something like this:

$$p=[0.26, 0.27, 0.235, 0.235]$$

Over time, each training sample will slightly tug and pull the weights in a certain way. However, over hundreds of samples, hopefully the learned probability distribution approximates the ground truth distribution:

$$\hat{p} \approx p = [0.50, 0.30, 0.15, 0.05]$$

In this way, an LLM can learn next-token prediction tasks with multiple plausible outcomes in pretraining by closely approximating the distribution of predictions in its training set.

Errata:

- Gradient descent more heavily penalizes weights that lead to a higher distance from the correct token. This is why, when we look at the coffee example, the resulting probability of water is reduced by 0.02, while the probabilities of tea and juice are only reduced by 0.005 each.
- A very large portion of the current innovation in LLM development nowadays is in post-training, where models are further refined to exhibit preferential behavior beyond just naive next-token prediction. That is out of scope in this section (we'll discuss it later).

#### How calibrated are LLM responses?

Can we ask an LLM how sure it is?

(For things that are uncertain, we may want a sense of figuring out if the LLM's responses are well-calibrated. How well can an LLM express its own uncertainty? Lots of work on this!)

1. Some work (e.g., ...) considers using the probabilities, and using that directly.
2. Other work just asks the LLMs what they think themselves. But LLMs are bad at reporting their own uncertainty.

(Show that LLMs are often bad at calibrating their own probabilities - there's a few papers on this)

This leaves some open questions around calibrating LLM responses:

## How can we think about calibration?

1. How do we measure calibration?
2. How do we measure calibration in training data?
3. How do we measure calibration in model training?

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
2. DPO/PPO? (unsure if relevant to bring up here)
3. RLVR
4. RLCR

An end-to-end worked out example:

...
