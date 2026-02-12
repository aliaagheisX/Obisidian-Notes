10-02-2026 05:41
Tags:

---
# Practical Bayesian Inference for Data Scientists

- hypothesis I like to call it (assumption)

### General
$$P(\text{assumption} | \text{Data}) = P(\text{assump}) * \frac{P(\text{Data} | \text{assump})}{P(\text{Data})} $$
1. $P(\text{assumption} | \text{Data})$ = posterior probability
2. $P(\text{assump})$ = Prior probability -> before observing the data.
3. $P(\text{Data} | \text{assump})$ = likelihood or probability of outcome
4. $P(\text{Data})$ = marginal = the total probability of the data under all possible hypotheses.

### What it used for
it used to update my probability/likelihood of assumption based on new knowledge

### First Application: A/B Testing
**task:** evaluate the effectiveness of a new feature (B) compared to the existing feature (A) on a website
**inputs:**
- $n_A$: Number of users exposed to feature A  
- $x_A$: Number of **conversion** for feature A  
- $n_B$: Number of users exposed to feature B  
- $x_B$​: Number of **conversion** for feature B
> small note: what's conversion?? = is simply the **desired action** you want the user to take.

#### Steps
(1) set symbols for events:
1. user converse => `C`
2. user expose to feature B => `B`
3. user expose to feature A => `A`
(2) **task translation**: $P(C | B)$ = ? and P(C | A) = ?

(3)
$$P(C|B) = P(C) \frac{P(B|C)}{P(B)}$$
$$P(C|B) = \frac{x_b}{n_b}$$
$$P(C) = \frac{x_a + x_b}{n_a + n_b}$$
$$P(B) = \frac{n_b}{n_a+n_b}$$


### Second Application: Naiive Bayes Classifiers

[[Guassian Naive Bayes]]
[[Multinomial Naive Bayes]]

#Todo compelete applications

---
## References
https://medium.com/@ryassminh/practical-bayesian-inference-for-data-scientists-b48aaca9395a
[[Basics Rules of Probability]]