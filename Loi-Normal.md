La loi normal est une distribution continue multivariée, où la variable aléatoire X suit un loi normal de paramètres <img src="https://latex.codecogs.com/gif.latex?\mu" title="\mu" /> et <img src="https://latex.codecogs.com/gif.latex?\sigma" title="\sigma" />.

<img src="https://latex.codecogs.com/gif.latex?X&space;\sim&space;N(\mu,&space;\sigma^2)" title="X \sim N(\mu, \sigma^2)" />


### Notes:
+ La loi normal est symmétrique par rapport à <img src="https://latex.codecogs.com/gif.latex?\mu" title="\mu" />
+ Une loi normal standard <img src="https://latex.codecogs.com/gif.latex?Z" title="Z" /> est tel que <img src="https://latex.codecogs.com/gif.latex?Z&space;\sim&space;N(\mu&space;=&space;0,&space;\sigma^2&space;=&space;1)" title="Z \sim N(\mu = 0, \sigma^2 = 1)" />
+ Une loi normal peut être réécrite comme une standard.
    * Si <img src="https://latex.codecogs.com/gif.latex?X&space;\sim&space;N(\mu,&space;\sigma^2)" title="X \sim N(\mu, \sigma^2)" /> alors <img src="https://latex.codecogs.com/gif.latex?Y&space;=&space;a&space;\cdot&space;X&space;&plus;&space;b" title="Y = a \cdot X + b" /> et <img src="https://latex.codecogs.com/gif.latex?Y&space;\sim&space;N(\mu'&space;=&space;a&space;\cdot&space;\mu&space;&plus;&space;b,&space;\sigma'&space;=&space;a&space;\cdot&space;\sigma)" title="Y \sim N(\mu' = a \cdot \mu + b, \sigma' = a \cdot \sigma)" />


### Support et paramètres

Puisque la loi normale est multi-variée, elle peut être négative et donc est défini pour tous chiffres positifs et négatifs

<img src="https://latex.codecogs.com/gif.latex?X&space;\in&space;\mathcal{R}" title="X \in \mathcal{R}" />

Ceci implique donc que <img src="https://latex.codecogs.com/gif.latex?\mu" title="\mu" /> peut être négatif; cependant, puisque <img src="https://latex.codecogs.com/gif.latex?\sigma" title="\sigma" /> représente l'écart-type, il est nécessairement positif.

<img src="https://latex.codecogs.com/gif.latex?\begin{matrix}&space;&&space;-\infty&space;<&space;&\mu&space;&<&space;\infty&space;\\&space;&&space;&\sigma^2&space;&&space;>&space;0&space;\\&space;\end{matrix}" title="\begin{matrix} & -\infty < &\mu &< \infty \\ & &\sigma^2 & > 0 \\ \end{matrix}" />

### Fonctions de densité et de répartition

La fonction de répartition de la loi normale n'est pas explicite. Au lieu, elle représente centrer et réduire l'observation <img src="https://latex.codecogs.com/gif.latex?x" title="x" /> avec sa moyenne <img src="https://latex.codecogs.com/gif.latex?\mu" title="\mu" /> et son écart-type <img src="https://latex.codecogs.com/gif.latex?\sigma" title="\sigma" /> pour obtenir une observation d'une loi normal standard <img src="https://latex.codecogs.com/gif.latex?Z" title="Z" /> de moyenne <img src="https://latex.codecogs.com/gif.latex?\mu&space;=&space;0" title="\mu = 0" /> et d'écart-type <img src="https://latex.codecogs.com/gif.latex?\sigma&space;=&space;1" title="\sigma = 1" />.

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}&space;f(x)&space;&=&space;\frac{&space;{e}^{-\frac{&space;(x&space;-&space;\mu)^{2}&space;}{&space;2&space;\sigma^{2}&space;}&space;}&space;}{\sqrt{2\pi}\sigma}&space;\\&space;F(x)&space;&=&space;\Phi\left(\frac{x&space;-&space;\mu}{\sigma}\right)&space;\\&space;\end{align*}" title="\begin{align*} f(x) &= \frac{ {e}^{-\frac{ (x - \mu)^{2} }{ 2 \sigma^{2} } } }{\sqrt{2\pi}\sigma} \\ F(x) &= \Phi\left(\frac{x - \mu}{\sigma}\right) \\ \end{align*}" />

### Moments

L'espérance et variance sont simplement les paramètres pour la loi Normal.

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}&space;E[X]&space;&=&space;\mu&space;\\&space;V(X)&space;&=&space;\sigma^2&space;\end{align*}" title="\begin{align*} E[X] &= \mu \\ V(X) &= \sigma^2 \end{align*}" />

### Autres moments

À noter que <img src="https://latex.codecogs.com/gif.latex?\bar\Phi\left(\frac{d&space;-&space;\mu}{\sigma}\right)&space;=&space;1&space;-&space;\Phi\left(\frac{d&space;-&space;\mu}{\sigma}\right)" title="\bar\Phi\left(\frac{d - \mu}{\sigma}\right) = 1 - \Phi\left(\frac{d - \mu}{\sigma}\right)" />.

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}&space;E[X&space;\times&space;1_{\{X&space;\le&space;d\}}]&space;&=&space;\mu&space;\cdot&space;\Phi\left(\frac{d&space;-&space;\mu}{\sigma}\right)&space;-&space;\sigma&space;\cdot&space;\frac{e^{\frac{-(d&space;-&space;\mu)^2}{2&space;\sigma^2}}}{\sqrt{2\pi}}&space;\\&space;E[min(X;d)]&space;&=&space;\mu&space;\cdot&space;\Phi\left(\frac{d&space;-&space;\mu}{\sigma}\right)&space;-&space;\sigma&space;\cdot&space;\frac{e^{\frac{-(d&space;-&space;\mu)^2}{2&space;\sigma^2}}}{\sqrt{2\pi}}&space;&plus;&space;d&space;\cdot&space;\bar\Phi\left(\frac{d&space;-&space;\mu}{\sigma}\right)&space;\\&space;\pi_{d}(X)&space;&=&space;(\mu&space;&plus;d)&space;\cdot&space;\bar\Phi\left(\frac{d&space;-&space;\mu}{\sigma}\right)&space;-&space;\sigma&space;\cdot&space;\frac{e^{\frac{-(d&space;-&space;\mu)^2}{2&space;\sigma^2}}}{\sqrt{2\pi}}&space;\\&space;e_{d}(X)&space;&=&space;(\mu&space;&plus;d)&space;-&space;\frac{1}{\bar\Phi\left(\frac{d&space;-&space;\mu}{\sigma}\right)}&space;\sigma&space;\cdot&space;\frac{e^{\frac{-(d&space;-&space;\mu)^2}{2&space;\sigma^2}}}{\sqrt{2\pi}}&space;\end{align*}" title="\begin{align*} E[X \times 1_{\{X \le d\}}] &= \mu \cdot \Phi\left(\frac{d - \mu}{\sigma}\right) - \sigma \cdot \frac{e^{\frac{-(d - \mu)^2}{2 \sigma^2}}}{\sqrt{2\pi}} \\ E[min(X;d)] &= \mu \cdot \Phi\left(\frac{d - \mu}{\sigma}\right) - \sigma \cdot \frac{e^{\frac{-(d - \mu)^2}{2 \sigma^2}}}{\sqrt{2\pi}} + d \cdot \bar\Phi\left(\frac{d - \mu}{\sigma}\right) \\ \pi_{d}(X) &= (\mu +d) \cdot \bar\Phi\left(\frac{d - \mu}{\sigma}\right) - \sigma \cdot \frac{e^{\frac{-(d - \mu)^2}{2 \sigma^2}}}{\sqrt{2\pi}} \\ e_{d}(X) &= (\mu +d) - \frac{1}{\bar\Phi\left(\frac{d - \mu}{\sigma}\right)} \sigma \cdot \frac{e^{\frac{-(d - \mu)^2}{2 \sigma^2}}}{\sqrt{2\pi}} \end{align*}" />

### Fonction génératrice des moments

<img src="https://latex.codecogs.com/gif.latex?M_X(t)&space;=&space;e^{\mu\cdot&space;t&space;&plus;&space;\frac{\sigma^2&space;\cdot&space;t^2}{2}}" title="M_X(t) = e^{\mu\cdot t + \frac{\sigma^2 \cdot t^2}{2}}" />

### Mesures de risque

La même idée de centrer & réduire la normal est représentée avec la modification de la TVaR et VaR d'une loi normal standard <img src="https://latex.codecogs.com/gif.latex?Z" title="Z" /> selon les paramètres <img src="https://latex.codecogs.com/gif.latex?\mu" title="\mu" /> et <img src="https://latex.codecogs.com/gif.latex?\sigma" title="\sigma" />  de la loi normal <img src="https://latex.codecogs.com/gif.latex?X" title="X" />.

<img src="https://latex.codecogs.com/gif.latex?\begin{align*}&space;VaR_{\kappa}(X)&space;&=&space;\mu&space;&plus;&space;\sigma&space;\Phi^{-1}(\kappa)&space;\\&space;&\Leftrightarrow&space;\mu&space;&plus;&space;\sigma&space;VaR_{\kappa}(Z)\\&space;TVaR_{\kappa}(X)&space;&=&space;\mu&space;&plus;&space;\frac{&space;\sigma&space;\cdot&space;{e}^{-\frac{&space;(\Phi^{-1}(\kappa))^{2}&space;}{2}&space;}&space;}{\sqrt{2\pi}}&space;\\&space;&\Leftrightarrow&space;\mu&space;&plus;&space;\sigma&space;TVaR_{\kappa}(Z)&space;\\&space;\end{align*}" title="\begin{align*} VaR_{\kappa}(X) &= \mu + \sigma \Phi^{-1}(\kappa) \\ &\Leftrightarrow \mu + \sigma VaR_{\kappa}(Z)\\ TVaR_{\kappa}(X) &= \mu + \frac{ \sigma \cdot {e}^{-\frac{ (\Phi^{-1}(\kappa))^{2} }{2} } }{\sqrt{2\pi}} \\ &\Leftrightarrow \mu + \sigma TVaR_{\kappa}(Z) \\ \end{align*}" />