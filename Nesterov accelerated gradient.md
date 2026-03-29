remember from [[SGD + Momentum Optimizer]] the momentum update
$$ \begin{aligned} 

v_t &= \gamma v_{t-1} + \alpha \nabla L(\theta) \\ 
\theta_t &= \theta_{t-1} - v_t 

\end{aligned} $$
## Idea 
I have **estimation** of direction of parameters without hard calculation
$$\text{Estimated Direction of } \theta_t \approx\theta_{t-1} - \gamma v_{t-1}$$
So, I might be smarter and avoid going full speed if I now I will go up on the hill

instead of calculating $\nabla L(\theta)$ calculate on $\nabla L(\theta - \gamma v_{t-1})$
$$ \begin{aligned} 

v_t &= \gamma v_{t-1} + \alpha \nabla L(\theta - \gamma v_{t-1}) \\ 
\theta_t &= \theta_{t-1} - v_t 

\end{aligned} $$
## More on algorithm
we still set $\gamma$ to be around 0.9

difference between Momentum & NAG in this image
**Momentum**
1. first calculate gradients $\nabla L(\theta)$ 
2. then takes big jump in  direction of <ins>updated</ins> accumulated gradients

**NAG**
1. first takes big jump in  direction of <ins>previous</ins> accumulated gradients
2. then calculate gradients and do correction
![[Pasted image 20260329024137.png]]

> This anticipatory update prevents us from going too fast and results in increased responsiveness, which has significantly increased the performance of RNNs on a number of tasks

