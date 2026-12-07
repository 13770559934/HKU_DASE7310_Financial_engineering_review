

## Valuation

### NPV

#### Annuity

##### $PV = C\sum_{t=1}^{n}\frac{1}{(1+r)^t} = C\left(\frac{1-(1+r)^{-n}}{r}\right)$

##### $FV = C\frac{(1+r)^n-1}{r}$

##### $a+ar+ar^2+\cdots+ar^{n-1} = a\frac{1-r^n}{1-r}$

### Bonds

#### YTM:  本质上就是 Bond 的 IRR​

#### Interest Rate Risk & Volatility: yields fall, bond price rise

##### $\dfrac{D}{1+y}$; where $y$ = interest rate

#### Duration

##### Duration ($D$) is the weighted average of the times when the bond's cash payments are received.$$D = \dfrac{t_1 \times PV(C_1)}{PV(\text{bond})} + \dfrac{t_2 \times PV(C_2)}{PV(\text{bond})} + \cdots + \dfrac{t_n \times PV(C_n)}{PV(\text{bond})} = \dfrac{\sum_{i=1}^{n} t_i \left( \frac{C_i}{(1+y)^{t_i}}\right)}{PV(\text{bond})} = \dfrac{\sum_{i=1}^{n} t_i \left(C_i/(1+y)^{t_i}\right)}{\sum_{i=1}^{n} \left(C_i/(1+y)^{t_i}\right)}$$


### Stock pricing on dividends


#### Perpetuity
##### Without growth: $PV\text{ of perpetuity} = \dfrac{\text{cash flow}}{\text{discount rate}} = \dfrac{C_1}{r}$

##### With growth: $PV\text{ of perpetuity} = \dfrac{\text{cash flow}}{\text{discount rate}} = \dfrac{C_1}{r-g}$

#### Return on Equity
##### $\mathrm{ROE} = \dfrac{\mathrm{EPS(Earnings per Share)}}{\text{Book Equity per Share}}$

#### Plowback Ratio
##### Plowback Ratio $= 1 - \dfrac{\text{Dividend per share}}{\text{Earnings per Share (EPS)}}$

#### Dividend Growth Rate
##### Dividend Growth Rate $= \mathrm{ROE} \times \text{Plowback Ratio} = \dfrac{\mathrm{EPS}}{\text{Book Equity per Share}} \times \text{Plowback Ratio}$


## Modern Portfolio Theory

### Risky & Risk-Free Assets

#### $\mathbb{E}[\tilde{r}] = \mathbb{E}[r] + \text{Expected Risk Premium}$ 

#### where $\tilde{r}$ is the annual rate of return of a market portfolio and $r$ is the annual rate of return of a risk-free asset.

### Diversification (for Equal-Weighted Portfolio)

#### what is a portfolio

#### Portfolio Expected Return

#### Portfolio Variance

##### Volatility is std

##### $x^{\top}\Sigma x$

###### where $\Sigma$ is the covariance matrix of stock returns with its $ij$-th element equal to $\sigma_{ij} := \mathrm{Cov}[R_i, R_j]$
###### where $x = [x_0 \ldots x_n]^{\top}$ is a vector of portfolio weights.

###### $\mathrm{Cov}(A,B)=\rho_{AB}\times SD(A)\times SD(B)$

##### Correlation: $\rho_{ij} := \frac{\mathrm{Cov}[R_i, R_j]}{\sigma_i \sigma_j}$

##### More than 2 Assets

###### $Var(R_p) = \frac{AvgVar}{n} + \left(1-\frac1n\right)AvgCov$
###### n is number of stocks 
###### $AvgVar = \frac{1}{n} \sum_{i=1}^{n} Var(R_i)$
###### $AvgCov = \frac{1}{n^2-n} \sum_{i\neq j} Cov(R_i,R_j)$

### Security Market Risk

#### $\beta_i^P = \frac{Cov(R_i,R_P)} {Var(R_P)}$

### Global Minimum Variance Portfolio

#### Two Assets

##### $x_1^{*} = \dfrac{\sigma_2^{2} - \sigma_{12}}{\sigma_1^{2} + \sigma_2^{2} - 2\sigma_{12}}$
##### $x_2^{*} = \dfrac{\sigma_1^{2} - \sigma_{12}}{\sigma_1^{2} + \sigma_2^{2} - 2\sigma_{12}}$


#### More than 2 assets

##### $x^{*} = (x_1^{*}, \ldots, x_n^{*})^{\top} = v\Sigma^{-1}e.$
##### $e := (1, \ldots, 1)^{\top}$ be the $n$-vector with all components equal to 1.
##### $\Sigma^{-1}e$ computes the vector with each component equal to the corresponding row sum of $\Sigma^{-1}$.
##### $v = \frac{1}{e^{\top}\Sigma^{-1}e}$ is the reciprocal of the sum of the all components in $\Sigma^{-1}$; $v$: the minimum variance.


### Mean-Variance Efficient(Risky Assets)

#### Portfolio Frontier: The set of all attainable risk-return combinations generated from a given set of assets, for a specified covariance (correlation) structure.
#### Efficient Frontier: The portion of the portfolio frontier that offers the highest expected return for a given level of risk.
#### Global Minimum Variance Portfolio (GMVP): The portfolio on the frontier with the lowest possible variance (or standard deviation).


### Mean-Variance Efficient(All Assets)

#### Sharpe Ratio: $\dfrac{\mu(x) - r_f}{\sigma(x)}$
#### Excess Expected Return: $\tilde{\mu} = \mu-r_f$
#### Tangency Portfolio: $x_T \propto \Sigma^{-1}\tilde{\mu}$

## CAPM(Capital Asset Pricing Model)

### Security Market Line
#### Graph of the CAPM
#### Security's expected excess return $\tilde{\mu}_i$ = security's beta $\beta_i$ × Market's expected excess return $\tilde{\mu}_M$

$$\tilde{\mu}_i = \beta_i \, \tilde{\mu}_M$$