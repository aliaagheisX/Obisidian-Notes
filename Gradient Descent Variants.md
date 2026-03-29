$$ \theta = \theta - \alpha \nabla_\theta L $$
## 1. Batch/vanilla Gradient 
compute $L$ for all samples
$$L(W, X) = \sum_i^N l_i + R(W)$$

> Batch gradient descent is guaranteed to converge to the global minimum for convex error surfaces and to a local minimum for non-convex surfaces.

## 2. Stochastic GD
updated on one random sample
* very noisy
* much faster
* allow online updates
* it help avoid local minim on non-convex loss fn
* But complicates convergence to the exact minimum

> However, it has been shown that when we slowly decrease the learning rate, SGD shows the same convergence behaviour as batch gradient descent

![[Pasted image 20260329014559.png]]

## 3. Mini-Batch GD
compute loss on random batch instead of sample
* reduces variance of $\theta$ updates $\rightarrow$ stable convergence
* uses GPU better 

## Problems w GD
1. choosing $\alpha$ lr   is very difficult (small convergence vs overshoot)
	* using `lr-schedulers` to adjust `lr` during training (annealing)
	  ***but*** since the schedulers-or-thresholds that they depend on are defined early before training start ==they are unable to adapt to dataset characteristics==
	* the same `lr` apply to all parameters (even that each parameter may have different frequencies on the other)
2. Trapping in Saddle Optimization points (*very common in High Dimensionality space*)
   ![[Pasted image 20260329015703.png]]
3. Trapping in Local minimum (especially if loss is not convex function)
4. oscillating around different dimensions (move quickly on 1 dimension and slow on other)
   ![[Pasted image 20260329020023.png]]
5. Noisy optimization steps -> for Stochastic/Mini-Batch