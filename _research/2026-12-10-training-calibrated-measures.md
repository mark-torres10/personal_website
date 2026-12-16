---
layout: single
title: "Developing calibrated language models for subjective tasks: a primer"
date: 2026-12-10 15:00:00 +0800
classes: wide
toc: true
categories:
- research
- all_posts
permalink: /research/2026-12-10-training-calibrated-measures
---

# Developing specialized calibrated language models for subjective tasks: a primer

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
3. This hidden representation is then projected onto an unembedding matrix, which takes as input the hidden representation $h$ and projects it against a vocabulary $V$ of possible tokens. This creates our *logits*, where each possible token (with dimensionality $\lvert V \rvert$) is weighted by the hidden representation $h$.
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

- Being a next-token predictor has been historically used as a slight against LLM intelligence. However, I find this comment to show poor understanding of how LLMs generate the next token; in the same way, when people speak, you could call them "next-token speakers" since people speak one word at a time. I challenge you, predicting the next token consistently is quite hard, and requires a comprehensive representation of the world that some may call intelligence!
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

Can we ask an LLM how sure it is? Whenever we use LLMs, we want to get a measure of how much we can trust the results. LLM calibration is a [very well-studied area of research](https://www.alphaxiv.org/abs/2311.08298), and this'll just be a high-level overview.

LLM calibration is often measured in three ways:

1. **Internal probabilities and logits**: Examine the logits and probabilities of models to see what weight it assigns to certain output tokens. The assumption implied here is that a higher logit value implies that a model is "more confident" about a certain answer. However, as past research shows (e.g., [this paper](https://www.alphaxiv.org/pdf/2412.14737)), a model assigning a high logit value is at best a directional signal that the model predicts that token to be the next likely completion, which is neither a statement about empirical truth nor a calibrated probability.
2. **Bootstrapping**: Repeatedly sample the model's outputs and build an empirical distribution of its next token completions. This method can be costly to run at scale. Examples of this work include [this paper](https://www.alphaxiv.org/pdf/2406.05213) and [this paper](https://www.alphaxiv.org/abs/2305.19187), both of which propose black-box methods of evaluating model uncertainty through bootstrapping.
3. **Verbalized confidence**: Prompt the model to state how confident it is in its answer. [Early work out of Anthropic](https://www.alphaxiv.org/abs/2207.05221) showed that this approach was very sensitive to prompting. [More recent work](https://www.alphaxiv.org/pdf/2607.20526) published in 2026 showed that models are still generally poor at verbalizing their own confidence, and that this might be unrelated to how accurate their responses are in reality.

Calibrating LLM responses as well as measuring calibration for LLMs is still an open area of research. LLMs are generally not explicitly trained to give uncertainty estimates, and any ability of theirs to do so is generally an artifact of the optimization process.

Errata:

- Internal and verbalized methods of LLM calibration may be in fact closely related, see [this recent work from Apple](https://www.alphaxiv.org/abs/2610.00827?overview=01a261e5-608f-7d77-a0eb-2aa385aff693) to learn more.

## How can we think about calibration?

For us to consider how to build calibrated machine learning models, we first need a framework for thinking about calibration.

1. How do we measure calibration?
2. How do we measure calibration in training data?
3. How do we measure calibration in the annotators labeling the training data?
4. How do we measure calibration in model training?

## How do we measure calibration?

The two most common metrics for measuring a model's calibration are:

1. Expected calibration error (ECE)
2. Brier score
3. Cross-entropy

Each of these metrics can be generalized to the multiclass case, but we'll focus on the binary class case for simplicity.

### Expected calibration error (ECE)

ECE partitions predictions into $M$ bins and compares the predicted probabilities to the actual observed frequencies in each bin. ECE is a weighted mean of the absolute difference between the predicted probabilities and observed probabilities within each bin.

$$ECE = \sum_{m=1}^{M} \text{Proportion of bin to entire dataset} * |\text{Observed rate in bin} - \text{Predicted rate in bin}|$$

More formally:

$$ECE = \sum_{m=1}^{M} \frac{|B_m|}{N}|(\frac{1}{|B_m|}\sum_{i \in B_m}y_i) - (\frac{1}{|B_m|}\sum_{i \in B_m}\hat{p_i})|$$

Given this example:

| Observation | Predicted $P(Y=1)$ | Actual $y$ |
| ---: | ---: | ---: |
| 1 | 0.10 | 0 |
| 2 | 0.20 | 0 |
| 3 | 0.20 | 1 |
| 4 | 0.40 | 0 |
| 5 | 0.50 | 1 |
| 6 | 0.60 | 0 |
| 7 | 0.80 | 1 |
| 8 | 0.80 | 1 |
| 9 | 0.90 | 1 |
| 10 | 0.90 | 0 |

Let's say we have 3 equally spaced bins:

| Bin | Count | Mean probability | Positive rate |
| --- | ---: | ---: | ---: |
| 0–1/3 | 3 | 0.1667 | 0.3333 |
| 1/3–2/3 | 3 | 0.5000 | 0.3333 |
| 2/3–1 | 4 | 0.8500 | 0.7500 |

This would give us an ECE of:

$$
\begin{aligned}
\text{ECE}
&= 0.3 \lvert 0.3333 - 0.1667 \rvert \\
&\quad + 0.3 \lvert 0.3333 - 0.5 \rvert \\
&\quad + 0.4 \lvert 0.75 - 0.85 \rvert \\[6pt]
&= 0.05 + 0.05 + 0.04 \\
&= \boxed{0.14}
\end{aligned}
$$

The ECE is a well-established way of measuring calibration. It has the benefit of allowing us to also decompose our error by bins, telling us what ranges of probabilities the model perhaps better or worse in. However, this can also be sensitive to our choice of binning as well.

### Brier score

The Brier score avoids binning altogether. Instead, it takes the mean squared error of the predictions.

$$\text{Brier score (BS)} = \frac{1}{N} \sum_{i=1}^{N}(\hat{p_i} - y_i)^2, y_i \in \{0,1\}, \hat{p_i} \in [0,1]$$

Like MSE, Brier score more heavily penalizes confident incorrect predictions than uncertain incorrect predictions.

| Observation | Predicted probability | Actual | Squared error |
| ---: | ---: | ---: | ---: |
| 1 | 0.10 | 0 | 0.01 |
| 2 | 0.20 | 0 | 0.04 |
| 3 | 0.20 | 1 | 0.64 |
| 4 | 0.40 | 0 | 0.16 |
| 5 | 0.50 | 1 | 0.25 |
| 6 | 0.60 | 0 | 0.36 |
| 7 | 0.80 | 1 | 0.04 |
| 8 | 0.80 | 1 | 0.04 |
| 9 | 0.90 | 1 | 0.01 |
| 10 | 0.90 | 0 | 0.81 |
| Total | | | 2.36 |

$$\text{Brier score} = \frac{2.36}{10} = 0.236$$

[More recent calibration work](https://www.alphaxiv.org/pdf/2511.10282) often prefers the Brier score, though both ECE and Brier score are often reported, due to ECE's sensitivity to binning. However, for highly imbalanced classes, Brier scores can also be deceiving (e.g., on a problem with a 1% positive rate, a naive model that always predict 0.01 achieves a BS of 0.0099), and for these cases the Brier Skill Score (BSS) can be used as an alternative.

### Cross entropy

Cross entropy is another score that we could optimize against. [Here is a primer on how cross entropy works](https://huggingface.co/blog/royswastik/cross-entropy-simplified). Cross-entropy is commonly used in supervised learning, but it also can be used for calibration. Cross-entropy has the useful property of penalizing confident incorrect answers, which is often used in supervised learning to push models towards correctness, but for our case can also improve calibration.

Conceptually, if it's expensive and costly to be confident and incorrect, the optimal solution would be for a model to properly hedge its bets and calibrate its response.

For a single outcome, the cross entropy loss is:

$$\text{Loss} = -\log(p_{\text{observed}})$$

Consider the case where we have a model predict if an online comment is offensive:

| Model | P(Offensive) | Loss if offensive | Loss if not offensive |
|---|---:|---:|---:|
| A | 0.51 | 0.673 | 0.713 |
| B | 0.80 | 0.223 | 1.609 |
| C | 0.99 | 0.010 | 4.605 |

We see that the more confident a model is that a piece of text is offensive, the more severely it gets penalized if it's in fact not offensive.

Consider the scenario where the comment is not offensive, but we predict it is offensive with probability $p$. In this scenario:

$$\text{Loss(p)} = -\log(1-p)$$

If we take the first derivatives:

$$\frac{\partial L}{\partial p} = \frac{1}{1-p}$$

Given this derivative, if we then take the limit:

$$\lim_{p \rightarrow 1} -\log(1-p) \rightarrow \infty$$

The more confident a model is *and* it turns out to be incorrect, the more the cross entropy loss function penalizes it.

We'll be using binary cross entropy (BCE) for our problem. Let $Y \in \{0,1\}$ be the sample space for outputs, $p$ be the probability of $Y=1$, and $1-p$ be the probability of $Y=0$. In that setup, there are two possible losses.

$$
L(y, p) =
\begin{cases}
-\log p & y = 1 \\
-\log(1 - p) & y = 0
\end{cases}
$$

We can combine these into a single expression with two terms (of which, only one will be expressed at a time).

$$
L(y, p) = \boxed{-y \log p - (1 - y) \log(1 - p)}
$$

Calculating this across a dataset of size $n$ gives us BCE:

$$\text{BCE} = -\frac{1}{n}\sum_{i=1}^N [y_i \log p_i + (1-y_i) \log(1-p_i)]$$

We see that, given the BCE cost function, in expectation the optimal prediction $\hat{p}$ matches the true population distribution $q$, giving us a calibrated measure. Given:

$$L(q, p) = -q \log p - (1 - q) \log(1 - p)$$

If we take derivatives w.r.t. $p$:

$$\frac{\partial L}{\partial p} = -\frac{q}{p} + \frac{1+q}{1-p} = \frac{p-q}{p(1-p)}$$

Setting this first derivative equal to zero:

$$\frac{p-q}{p(1-p)} = 0 \rightarrow p^* = q$$

For $0 < p < 1$, this function is strictly convex, and we see with the second derivative that this optimal solution is the global minimum:

$$\frac{\partial^2 L}{\partial p^2} = \frac{q}{p^2} + \frac{1-q}{(1-p)^2} > 0$$

Errata:

- Cross-entropy, like the Brier score, turns out to be a proper scoring rule, one where the unique optimal strategy, in expectation, is to learn the true distribution.

## What if our ground truth is itself uncertain?

So far, we've largely assumed that we know what the ground truth looks like. However, for many tasks, the ground truth is not straightforward.

### Types of uncertainty

We distinguish between two kinds of uncertainty:

1. **Epistemic uncertainty (aka systematic uncertainty)**: a knowable uncertainty that could be solved with better information about the environment, the problem, etc. This can be thought of as a "knowable unknowns".
2. **Aleatoric uncertainty (aka stochastic uncertainty)**: an unknowable uncertainty that, even with perfect information about the environment, would still remain unknown. This can be thought of as "noise" or "unknowable unknowns".

Epistemic uncertainty can be reduced if we have the right model for a stochastic process, while aleatoric uncertainty is uncertainty that remains even after we know the oracle probability distribution.

We can describe uncertainty in the following way:

$$
\underbrace{\text{Uncertainty}}_{\text{Total}} = \underbrace{\text{Epistemic}}_{\text{Reducible}} + \underbrace{\text{Aleatoric}}_{\text{Irreducible}}
$$

Let's take the example of flipping a coin:

1. **Epistemic uncertainty**: We might not know if a coin is fair or not. If we flip 10,000 times though, we'll have a pretty confident sense of the bias of the coin.
2. **Aleatoric uncertainty**: However, knowing the empirical probability of heads doesn't tell us with certainty what the outcome of the next coin flip is.

### Uncertainty inherent in the task itself

Consider the following questions that we might want an LLM to be able to answer:

1. **Verifiable**: "What is the capital of France?": for this question, if the model is exposed to that information, it can learn it.
2. **Future outcomes**: "Will it rain tomorrow?": this is inherently uncertain, so the model can make a probabilistic prediction.
3. **Subjective**: "Is this comment offensive?": this is subjective and dependent on context, interpretation, and individual human preferences.

We'll focus specifically on subjective questions for the rest of the writeup.

Let's imagine asking 10,000 annotators to rate comments as offensive or not. Increasing the number of annotators lets us be more confident about the population-level level of agreement (reducing epistemic uncertainty). However, it doesn't actually tell us about whether an individual person would find the comment offensive (aleatoric uncertainty).

For subjective tasks, we see that there is irreducible aleatoric uncertainty due to individual preferences and differences in annotators. We can learn aggregated population-level preferences without being able to make individual-level statements. For subjective tasks, there is meaningful human disagreement, and we want a way to model that during model development.

## What if human annotators themselves are inconsistent?

Training a model on a subjective task requires that we collect ground truth labels from human annotators. However, because these tasks are subjective, human annotators in and of themselves will be inconsistent.

Our running example here will be trying to learn to answer the question "is this post offensive?". For this, we ask 10,000 annotators to review a set of posts and rate them as offensive or not.

When reviewing the quality of our annotations, there are a few questions to consider:

1. **Population representativeness**: Did we recruit annotators whose opinions would be representative of what preferences we want the model to learn? This is especially important for subjective tasks around language and content moderation. Work from [Google Jigsaw](https://www.alphaxiv.org/pdf/2205.00501) found that, for example, content from minority communities (e.g., African-American, LGBTQ) was curated significantly differently by generic annotator pools vs. pools representative of the populations. If we want to train a model to learn what makes a post offensive, whose opinions are we learning?
2. **Inter-annotator agreement**: Do different annotators agree with each other?
3. **Intra-annotator reliability**: Does the same annotator make consistent judgments over time? If we ask them to rate the same post (or similar posts) today versus 3 months from now, would they rate it the same?
4. **Annotation validity and definition**: Are annotators actually measuring the construct we intended to measure? Did we give them sufficient training, curated samples, and instructions so that they're annotating for specifically the construct we care about, and nothing else?
5. **Annotator calibration**: If we ask the annotators to give their response on a scale (either a confidence score, or "how offensive is this?") as opposed to a binary measure, are their scores calibrated? Are they the sort of person who, on a scale of 1-5, gives every offensive comment a 5, or are they the sort of person who gives the median offensive comment a 3 and reserves a 5 for deeply offensive comments?

### Inter-annotator and intra-annotator measures

Some problems in annotator consistency can be easily resolved with better experimental design:

1. Annotators misunderstood the instructions.
2. Annotators lack relevant context.
3. Annotators were inattentive.

However, even with perfect experimental design, we will still see disagreement in annotations due to genuine inter-annotator and intra-annotator differences.

We can see this if we formalize a human annotation as being generated by a conditional distribution, with $x_i$ being the item annotated and $a_j$ being the annotator:

$$Y_{ij} \sim P(Y | X = x_i, A = a_j)$$

Let's remove the conditioning on the annotator. This allows us to express the population-level distribution as:

$$Y \sim P(Y | X = x)$$

We can express the variance of the sampling distribution as $\text{Var}(Y)$ and then decompose it using the law of total variance, whose general form is:

$$\text{Var}(Y) = \mathbb{E}[\text{Var}(Y|X)] + \text{Var}(\mathbb{E}[Y|X])$$

For a fixed item $X=x$ and given our free parameter $A$ representing the annotation variance by the choice of annotator, we can express this as:

$$
\begin{aligned}
\text{Var}(Y \mid X = x)
&= \underbrace{\mathbb{E}_{A}[\text{Var}(Y \mid X = x, A)]}_{\text{Within-annotator variability}} \\
&\quad + \underbrace{\text{Var}_{A}(\mathbb{E}[Y \mid X = x, A])}_{\text{Between-annotator variability}}
\end{aligned}
$$

This decomposition (not unique to our problem, but rather a rehashing of the law of total variance) helps us understand where to measure inconsistencies in our annotations.

To measure how consistent (or inconsistent) annotators are, we have a few commonly used measures:

#### Inter-rater reliability (IRR)

IRR is most often measured between two annotators, as the percentage of annotations that are shared between two annotators. An average IRR of 0.80 means that, across annotators agree with each other an average of 80% of the time. IRR is a basic reported metric, though it doesn't tell us anything about whether a certain IRR is good on the given dataset. Other measures exist to give us metrics normalized across contexts and datasets.

#### Cohen's kappa

Cohen's $\kappa$ takes the IRR and corrects it for what we would expect by chance given the marginal distributions of the annotators.

For example, let's say we have the same task of rating comments as offensive or not, and Annotator A and B agree 85% of the time. In that setup, their IRR is 0.85. Let's say that Annotator A rates 40% of posts as being offensive, while Annotator B rates it as such 35% of the time. If we randomly reassign posts as offensive of not based on each annotator's base rates, they would both label a post offensive 14% of the time ($0.40 \times 0.35$) and non-offensive 39% of the time ($0.60 \times 0.65$), meaning that we expect that by chance, the two annotators would agree 53% of the time. The two annotators agreed 85% of the time, and by chance they would've agreed 53% of the time. There's 47% of agreement above and beyond chance that's on the table (100% - 53%), and the annotators agreed 32% above and beyond chance (85% - 53%), giving a Cohen's $\kappa$ value of 32/47, or 0.68.

Cohen's $\kappa$ establishes a baseline for how much agreement we get for free, given individual labeling tendencies of each annotator, and then measures how much additional agreement was achieved. Cohen's $\kappa$ can be used as a measure of either inter-rater reliability (comparing two different annotators) or intra-rater reliability (comparing the same annotator across two time points or samples).

Errata:

- There exists a multi-annotator equivalent of this measure, called Fleiss' $\kappa$.
- There is also a similar statistic, Krippendorf's $\alpha$, calculated similar to Cohen's $\kappa$, but from the perspective of disagreement, rather than agreement.

#### More advanced measures of consistency

IRR and Cohen's $\kappa$ are the two most commonly cited measures of annotator reliability. Here are some more advanced measures that have been introduced:

- Cross-replication reliability (xRR): If we repeated the annotation experiment with another group of people, how consistently would individuals across groups agree? We may want to see if an experiment's results will replicate across different annotators. xRR allows us to compare annotators across experiments and replications for the same task. This is the generalized cross-replication version of Cohen's $\kappa$, [introduced by Google in 2021](https://aclanthology.org/2021.acl-long.548.pdf).
- k-rater reliability (kRR): If we repeated the annotation experiment, how reliably would we reproduce the aggregated labels? This is important to consider as most machine learning tasks are trained on majority labels, but measures like IRR and Cohen's $\kappa$ work at the level of individual annotators. kRR tries to reconcile this gap by reviewing the aggregated majority labels and comparing them against the labels provided by $k$ random new annotators given the same items.

### Do these problems get solved if we use LLM annotators instead of human annotators?

What happens if we ask an LLM to do annotation instead of human annotators? This is a widely studied area of research given how much more scalable it is to annotate using language models. The findings, in large part, suggest that LLMs, especially modern ones, are good first pass annotators for many tasks and can generally predict what a pool of human annotators would label. The performance of LLM annotators depends on factors such as the complexity of the task and the fidelity to human performance required. [Research from 2023](https://www.alphaxiv.org/abs/2303.15056) and [2024](https://www.alphaxiv.org/pdf/2304.06588) found LLMs to outperform crowdsourced annotation workers for certain tasks, and [work published from Harvard in 2026](https://www.alphaxiv.org/abs/2609.22133) demonstrates that LLMs can annotate political science tasks on par with humans. The reliability and consistency of LLMs is still task-specific and a largely open-question, and [some research](https://www.alphaxiv.org/pdf/2512.09662 ) does suggest that aggregated LLM labels are generally well-calibrated against aggregated human labels, even if there is still poor calibration against individual labels.

LLM-driven annotation is commonly used in a large part of AI development and research, often complemented by high-quality annotation labels from companies such as Mercor and Snorkel. At the present, LLM-driven annotations can, with caveats, be used as a cheap and lossy replacement for human annotations, and increasingly will likely get better as LLMs improve at [simulating human preferences](https://docs.google.com/presentation/d/1Cut03YMtsMFAKZo3l5LR3XblQBoz25DkCypbmZID8io/edit?usp=sharing).

### The implications of annotator reliability on building models for subjective tasks

Human disagreement in the training data isn't necessary bad. For subjective tasks, we ideally want to learn a representative range of human perspectives and opinions. However, we want to disambiguate between disagreement stemming from legitimate differences in perspectives as opposed to disagreement stemming from poor annotator reliability. By having a language for understanding annotator reliability, we can get a sense for what portion of the disagreement in our training data represents meaningful signal of human preferences that we then want our model to be able to learn.

## Training calibrated models for subjective tasks

Now we'll consider some of the factors related to developing calibrated models for subjective tasks. For simplicity's sake, we'll assume that the models are designed to do one specific task really well, rather than being a more generic language model or decision model.

We'll use the same running example as before:

- Our task is "can we train a model that can tell if a post or comment online is offensive?"
- We collect 20,000 unique posts.
- For each post, we get 5 human annotations. This gives us a total of 100,000 annotations.

### The decisions for us to consider

There are a few decisions for us to consider when developing our model:

1. What do we want our model to learn?
2. Do we want to use soft or hard labels?
3. What's the training objective?
4. What optimization method do we want to consider?
5. What model architecture do we want to use?
6. How do we update parameters?

We'll do a deeper dive on a subset of these as it pertains to these decisions being affected by our goal of learning subjective tasks in particular.

### What do we want our model to learn?

We need to define specifically what it is that our model is trying to learn. Let's say that, as with our running example, we want to build a model to predict whether or not a post is offensive, and for a given post, it returns the label "offensive" with $p=0.9$. What does $p=0.9$ mean?

1. **Prevalence**: $p$ can represent the proportion of people who would agree with that label. For example, a $p$ of 0.9 might mean that, if you asked 10 people "does this post have offensive content", 9 out of 10 would say yes.
2. **Confidence**: $p$ can represent how confident someone is about their prediction. For example $p=0.9$ might mean that a human (or model) is 90% sure that there is offensive content in the post.
3. **Severity**: $p$ can represent the severity of a label. For example, given Post A ($p=0.6$) and Post B ($p=0.3$), we might claim that Post A is twice as offensive as Post B.

We'll take inspiration from the [Perspective API](https://support.perspectiveapi.com/s/about-the-api-faqs?language=en_US), an API developed by Google's Jigsaw team with the expressed purpose of improving online conversations. Moderating online conversations requires being able to build machine learning classifiers for subjective traits such as toxicity and agreeableness, so the team has spent years thinking about our current problem.

For the Perspective API, probabilities returned by their model indicate *prevalence*; a probability of 0.9 suggests that out of 10 people, 9 would agree with the label assigned. We also will use this definition. This allows us to:

1. Bypass questions around confidence and comparison, both of which are difficult to clearly describe and therefore calibrate.
2. Crowdsource the operationalization of certain terms. We don't have to deeply train any annotators on a specific definition, nor do we have to defend a very specific and nuanced definition of a concept, instead leaving it to annotators to evaluate using their judgment.
3. Generalize across different perspectives. Annotators will use different perspectives and evaluation criteria, and we don't want our model to insist on using a single person's viewpoints. Rather, we want our model to generalize across perspectives.

### Soft vs. hard labels

Each annotator labels a post as either offensive or not. We collect those annotations and then decide what label to assign per post. We have two ways of doing this:

1. **Hard label**: We take the majority class as the label. This creates an easy training signal (strictly binary), but it discards disagreement.
2. **Soft label**: We take the average label. This is more challenging to learn but it preserves disagreement.

It might look something like this:

| Post | Individual annotations | Hard label (majority) | Soft label |
| --- | --- | ---: | ---: |
| A | 1, 1, 1, 1, 1 | 1 | 1.0 |
| B | 1, 1, 1, 1, 0 | 1 | 0.8 |
| C | 1, 1, 1, 0, 0 | 1 | 0.6 |
| D | 1, 1, 0, 0, 0 | 0 | 0.4 |
| E | 1, 0, 0, 0, 0 | 0 | 0.2 |
| F | 0, 0, 0, 0, 0 | 0 | 0.0 |

Let's assume that we're using a language model with a binary classification head. We learn a single scalar logit:

$$w \in \mathbb{R}^{768}, b \in \mathbb{R}$$
$$z = h^{\top}w + b, z \in \mathbb{R}^{1x1}$$

We then apply a sigmoid to get the probability given the logit:

$$p = \sigma(z) = \frac{1}{1 + \exp^{-z}}$$

To evaluate this, we can use binary cross-entropy loss (BCE):

$$L(y,p) = -y \log p - (1-y) \log(1-p)$$

This has two parts:

1. $-y\log p$: penalizes assigning insufficient probability to the positive class.
2. $-(1-y)\log(1-p)$ penalizes assigning insufficient probability to the negative class.

#### Option A: Training with hard labels

When we train with a hard label, the model is incentivized to maximize the probability assigned. Let's take the case for example where our hard label is $y=1$:

Our loss is:

$$L = -1\log p - (1-1) \log (1-p) = -\log p$$

This loss is minimized with a higher probability $p$: $$\log (1) = 0 \rightarrow \text{Loss = 0}$$
$$\log(0.1) = -1, \rightarrow \text{Loss = 1} $$
$$\log(0.01) = -2, \rightarrow \text{Loss = 2}$$

#### Option B: Training with soft labels

If we train with soft labels, our label becomes the proportion of offensive judgments. Let's say that 4/5 people rated a post as offensive, giving us $q=0.8$.

If we substitute that into the same loss function:

$$L = (-0.8) \log p - 0.2 \log (1-p)$$

Our loss is now simultaneously penalized for both (a) assigning too little probability to the offensive class and too little probability to the non-offensive class.

The hard label only cares about if the prediction is correct and if it assigns a high probability, whereas the soft label cares about assigning the correct probability.

In fact, we can actually empirically show that, when using soft-label predictions, the loss is minimized when the predicted probability matches the actual probability:

$$L = -q \log p - (1-q) \log (1-p)$$

If we differentiate with respect to $p$:

$$\frac{\partial L}{\partial p} = -\frac{q}{p} + \frac{1-q}{1-p} \rightarrow \frac{-q(1-p) + p(1-q)}{p(1-p)}$$

$$\frac{\partial L}{\partial p} = \frac{p-q}{p(1-p)}$$

Setting equal to zero to find the minimum:

$$\frac{p-q}{p(1-p)} = 0 \rightarrow p^{*} = q$$

Theoretically, the optimal solution has the model learning the value that approximates the real distribution probability. Of course, a real model will have lots of training examples. But, defining our problem in this way gets us closer to a model that learns a calibrated representation of our problem.

During backpropagation, using soft labels makes weight updates smoother (since the delta being backpropagated isn't as extreme). Hard labels push the model towards certainty, while soft labels push it towards something that more directly approximates a wider range of values.

### Model development: supervised learning

The most straightforward option to consider is using supervised learning to learn the intended behavior. We can consider a setup such as:

1. Load an existing language model.
2. Add a classifier head (or fine-tuning the existing unembedding layer).
3. Define the output (either a single sigmoid probability from the classifier head, or normalized probabilities generated from the logits of the unembedding layer).
4. Fine-tune the model accordingly.

We can consider two ways of fine-tuning the weights:

1. Head-only training (or the unembedding layer).
2. LoRA fine-tuning.

For each training example (or minibatch), the process might look something like this:

1. Pass the post through the language model.
2. Obtain the predicted probability $\hat{p}$.
3. Retrieve the soft label $q$.
4. Calculate binary cross-entropy.
5. Backpropagate accordingly.

### Possible model development alternatives

We might consider two alternative approaches towards developing models for this specific task:

#### Why not reinforcement learning?

We might be interested in reinforcement learning if we want to maintain the model's generative capabilities. However, there are a few reasons for us to err towards using other approaches.

1. If we want strictly a classifier, then a supervised learning approach is much more straightforward. A solution around reinforcement learning has more degrees of freedom and sources of variance for us to consider. We would have to consider how we define a reward, define a reward model, and how we sample our responses and assign rewards accordingly. In contrast, for a supervised learning approach, we can directly optimize against the explicit cost function and backpropagate.
2. We don't have an open-ended or sequential decision-making problem that would require the model to sample multiple strategies and work on longer-horizon tasks. This task is easily verifiable (holding data and annotator biases constant), and a lot of the work comes in defining what we are verifying against, rather than any sort of complexity inherent in the task itself.
3. Reinforcement learning incentivizes models to [put probability mass on high reward outputs and express overconfidence](https://arxiv.org/pdf/2603.09117) without a correction for uncertainty (though approaches such as [RLCR](https://arxiv.org/pdf/2507.16806) try to correct for this).

#### Why not decision models?

We may also consider using decision models for this task. Decision models are a new form of language model, introduced by [Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev), designed for calibrated decision-making tasks. [Rao et al., (2026)](https://arxiv.org/pdf/2612.17970) and [this writeup by Cameron Wolfe](https://cameronrwolfe.substack.com/p/decision-models) are good resources for learning more about decision models. I [previously wrote an article](https://markptorres.com/research/2026-09-19-using-jev-for-classification) describing using Jev for social science tasks.

[Baseten](https://labs.baseten.co/articles/mammoth-1-and-elephant-1-frontier-decision-models) wrote a comprehensive article on building their own open-weight decision models by fine-tuning Qwen. They describe the full process of developing the decision models, including:

1. Architectural changes made to the Qwen architecture to support decision models.
2. The data mixture used.
3. Training objective.

The loss function they use is cross-entropy plus a Brier term (a correction objective similar in spirit to RLCR):

$$\text{Loss} = - \sum_{i=1}^N y_i \log p_i + \lambda \sum_{i=1}^k (p_i - y_i)^2, \lambda = 1$$

We could arguably use decision models and it is an empirical question worth testing. However, the loss function they use for training the model mirrors our supervised learning task. Therefore, any improvements we expect to see would likely just come from (a) the architectural changes proposed in this approach, or (b) the extensive fine-tuning on the specific data mix used.

A natural baseline, then, is to start with supervised learning, see the results, and then consider the option of a decision model, noting that the calibration-specifc loss function for decision models can just as well be used for supervised learning. The [Baseten writeup](https://labs.baseten.co/articles/mammoth-1-and-elephant-1-frontier-decision-models) as well as [Rao et al. (2026)](https://arxiv.org/pdf/2612.17970) are good references for specifics in model architecture and model training specs.

## Conclusion

When building specialized calibrated models for subjective tasks, the work encompasses more than just training a model to get the right answer:

1. What does it mean to be correct when humans themselves disagree?
2. Whose perspectives do we want our model to represent?
3. What are we measuring, and how reliably can we measure it?
4. What behavior does our training objective promote, and is this what we intended?
5. What does uncertainty mean for our task, and how can our model represent it?

By learning distributions of human judgments rather than predicting majority opinions, we can design systems that better represent the diversity of human perspectives. This is especially true as we consider models being used beyond just verifiable tasks, but rather are being closely integrated into social spaces alongside humans. Model development for subjective tasks should reflect the messy reality of human disagreement, not by attempting to eliminate uncertainty, but by learning to accurately characterize it.
