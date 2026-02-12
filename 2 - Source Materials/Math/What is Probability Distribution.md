10-02-2026 04:57
Tags:  [[probability]] [[ml]]

---
# What is Probability Distribution

### Very Niche Definition
a **probability distribution** is a [function](https://en.wikipedia.org/wiki/Function_\(mathematics\) "Function (mathematics)") that gives the probabilities of occurrence of possible **events** for an [experiment](https://en.wikipedia.org/wiki/Experiment_\(probability_theory\) "Experiment (probability theory)").[](https://en.wikipedia.org/wiki/Probability_distribution#cite_note-:02-1)

### My Definition
1. it is a mathematical equation or function
2. try to represent the shape of the real world data *which we don't have* by using samples we have 
3. by collecting a subset data from real world (e.g. weight of attending students -> we can write equation that predict **probability/likelihood** absent students weights) 
   (i.e it tells  which are common weights, which are rare)
4. for ml words: we have `x_train` but we don't have `x_test` 
   so we say we can fit/predict an equation that represent most of the world of `x`) but we can say it with some confidence
5. ![[from_histogram_to_distribution.png]]
	from actual sampled data (histogram) -> estimate distribution (curved lines)
6. how can we estimate  distribution -> by [[maximizing likelihood]] 
	- by finding parameters $\theta$ that maximize: $\max \mathcal{L}(\theta \mid \text{Data})$
	- where $\theta$ represent parameters of equation  that describe   distribution

---
## References
https://en.wikipedia.org/wiki/Probability_distribution