La loi normal est une distribution continue multivariée

<img src="https://latex.codecogs.com/gif.latex?X&space;\sim&space;N(\mu,&space;\sigma^2)" title="X \sim N(\mu, \sigma^2)" />

Support

<img src="https://latex.codecogs.com/gif.latex?X&space;\in&space;\mathcal{R}" title="X \in \mathcal{R}" />

Paramètres

<img src="https://latex.codecogs.com/gif.latex?\begin{matrix}&space;&&space;-\infty&space;<&space;&\mu&space;&<&space;\infty&space;\\&space;&&space;&\sigma^2&space;&&space;>&space;0&space;\\&space;\end{matrix}" title="\begin{matrix} & -\infty < &\mu &< \infty \\ & &\sigma^2 & > 0 \\ \end{matrix}" />

Densité

<img src="https://latex.codecogs.com/gif.latex?f(x)&space;=&space;\frac{&space;{e}^{-\frac{&space;(x&space;-&space;\mu)^{2}&space;}{&space;2&space;\sigma^{2}&space;}&space;}&space;}{\sqrt{2\pi}\sigma}" title="f(x) = \frac{ {e}^{-\frac{ (x - \mu)^{2} }{ 2 \sigma^{2} } } }{\sqrt{2\pi}\sigma}" />

Répartition
+ Non explicite, representé comme:

<img src="https://latex.codecogs.com/gif.latex?\Phi\left(\frac{x&space;-&space;\mu}{\sigma}\right)" title="\Phi\left(\frac{x - \mu}{\sigma}\right)" />

Quantile (VaR)

<img src="https://latex.codecogs.com/gif.latex?\mu&space;&plus;&space;\sigma&space;\Phi^{-1}(\kappa)" title="\mu + \sigma \Phi^{-1}(\kappa)" />

TVaR

<img src="https://latex.codecogs.com/gif.latex?\begin{aligned}&space;f(x)&space;&=&space;\mu&space;&plus;&space;\frac{&space;\sigma&space;\cdot&space;{e}^{-\frac{&space;(\Phi^{-1}(\kappa))^{2}&space;}{2}&space;}&space;}{\sqrt{2\pi}}&space;\\&space;&\Leftrightarrow&space;\mu&space;&plus;&space;TVaR_{\kappa}(Z)&space;\end{aligned}" title="\begin{aligned} f(x) &= \mu + \frac{ \sigma \cdot {e}^{-\frac{ (\Phi^{-1}(\kappa))^{2} }{2} } }{\sqrt{2\pi}} \\ &\Leftrightarrow \mu + TVaR_{\kappa}(Z) \end{aligned}" />