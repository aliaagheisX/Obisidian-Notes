10-02-2026 05:28
Tags: [[probability]]

---
# Basics Rules of Probability

1. if $O = {O_0, O_1, ...}$ represent all outcomes of $E$ then $\sum P(O_i) = 1$
2. $P(A | B) = P(A) + P(B) - P(A \& B)$
3. conditional probability
	$P(A \& B) = P(B|A) * P(A)$
	or
	$P(A|B)=\frac{P(A\&B)}{P(B)}$
	![[Pasted image 20260210054103.png]]
4. independence events vs `conditional` independence
	1. independence events: $P(A \& B) = P(A) * P(B)$
	2. conditional ...: $P(A \& B | C) = P(A | C) * P(B | C)$
		they are independent under a condition only
	[[Gemini example of difference between independence and conditional independence]]
5. marginal probability![[Pasted image 20260210053552.png]]
	Marginal probability is the probability of a single event occurring, **ignoring** the other variables. You simply look at the totals in the margins (the far right column or the bottom row)
	![[Pasted image 20260210053743.png]]
	$P(\text{Drive}) = P(\text{Drive} \& \text{Packed}) + P(\text{Drive} \& \text{Buy})$



---
## References
[[Essam Notes]]
