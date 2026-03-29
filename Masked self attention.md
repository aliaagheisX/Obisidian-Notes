
if I have input $W_{n.|V|}$ sequence $[w_1, w_2, w_3,...,w_n]$ where each $w_i$ are one hot encoded 
1. get embeddings $$X_{n.d} = W_{n.|V|} \cdot E_{|V|.d}$$
2. get attn weights using $Q_{d.d}, K_{d.d}$ $$\text{attention scores}_{n.n} = X_{n.d}Q_{d.d} K^T_{d.d}X^T_{d.n}$$ **if it's decoder** we need to ==mask out future value== (to not cheat out/to enforce to learn future) so we set diagonal to zeros
   ![[Pasted image 20260304233107.png]] we need to get attention weights (importance foreach keyword on current keyword) -> we take SoftMax around rows so the sum of row1 = 1 $$\alpha_{n,n}=Softmax(X.Q.K^T.X^T)$$ notice now all -inf become after SoftMax zeros
3. now let's get output of block $O_{n,d}$ by using $\alpha$ and $V_{d.d}$ 
   we want to foreach token $O[i]$ to be vector of weighted sum $$O[i]_{d} = \sum_j \alpha_{ij} \cdot V[j, \text{all}]$$ to vectorize it we say $$O = \alpha_{n,n}\cdot V_{d,d}$$
  