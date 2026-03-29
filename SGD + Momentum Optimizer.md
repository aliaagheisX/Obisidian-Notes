![[Pasted image 20260329020046.png]]

> Momentum is a method that helps accelerate SGD in the relevant direction and dampens oscillations

>**Physically** it is ability of object to resist stop $M = \text{mass} * \text{velocity}$  

in other words it push weights more in the directions they are likely moving to -- and the force of push depends on *Magnitude of gradient in that direction*

$$v_t = \gamma v_{t-1} + \alpha \nabla_\theta L(\theta)$$
$$ \theta = \theta - v_t$$
where $v$ is velocity $\rightarrow$ so $\rightarrow$ it's like moving average
$\gamma$ represent the power of momentum or how much likely I consider old movements **usually 0.9 - 0.99** 

>Essentially, when using momentum, we push a ball down a hill. The ball accumulates momentum as it rolls downhill, becoming faster and faster on the way (until it reaches its terminal velocity if there is air resistance, i.e. γ<1)

## Results
1. As a result we gain less oscillation & faster convergence
   ![[Pasted image 20260329020957.png]]
2. Another result it push ball from local-minimum & saddle points
3. It average noise coming from mini-batch
4. BUT it may affect coming closer to global minimum since it will overshoot
