# Derivatives（衍生品） 

## Derivatives Market
### 
## Forward Contracts

### Terminology
#### long position
#### short position

#### bid
#### offer

### Forward Contracts

#### Delivery Price(K): 交割价格（The price write in the forward contract, it cannot change）
#### Futures Price: 可以随市场变化的
#### $S_T$: spot price of the asset when contract is matured 

### Future Contracts = Forwards Contracts (but future traded on an exchange)

## Hedging Strategies (Tools to form a barrier of risk)

### Short Hedges(空头头寸)

### Long Hedges(多头？)

### Basis Risk
#### Basis(t) = $S_T(t)$ - Futures Price(t)
#### Basis risk arises because of the uncertainty about the basis when the hedge is closed out

### Effective Price

#### Original Formula:  

#### For Long hedge: net amount paid to buy the asset ($F_1 + b_2$)

#### For short hedge: net amount received to sell the asset ($F_1+ b_2$)


## Cross Hedging

### If we want to sell/buy futures on X, but if no X on the market you can choose Y, which is the most highly positively correlated with X

### Basis Risk for Cross Hedging
#### When asset being hedged = underlying asset of futures
#### asset being hedged $\neq$ underlying asset of futures  

#### $h$ units of Y (on future market, F) to hedge one unit of X(asset being hedged, S)

### Minimum Variance Hedging Ratio
 
#### $h^* = \rho_{\Delta S^X \Delta F^Y} \times \left(\dfrac{\sigma_{\Delta S^X}}{\sigma_{\Delta F^Y}}\right)$

##### 其中 $\rho_{\Delta S^X \Delta F^Y}$ 为 S 与 F 的相关系数;

### Hedging Effectiveness

#### 当使用 minimum variance hedge ratio $h^*$ 时, $e = \rho^2$

### Practice
#### optimal number of contract
#### dollar value

## Important Interest Rates

### Treasury Rate

### London Interbank Offered Rate(LIBRO)

### Federal Funds Rate

### Repurchase Agreement(Repo) Rate

## Zero-Coupon(Zero) Rates

### For maturity T, it is the interest rate earned on investment that provides a payoff at time T.


## Forward Rate

### Forward zero rate

#### It is the zero rate at a future time point implied by today's zero rates

#### How to calculate it?  $R_F = \frac{R_2 T_2 - R_1 T_1}{T_2 - T_1}$

### Forward Rate Agreements(FRA)

#### It is a forward contract that a certain rate will apply to a certain principle during a certain future time period. 

#### How to calculate the worth of on FRA


## Prerequisite Knowledge

### Short selling（做空）

### Arbitrage（套利）



## Futures & Forwards Prices

### Futures/Forwards Price of Asset without income
#### It's related with risk-free rate
#### $F_0 = S_0 e^{r_f T}$

### Futures/Forwards Price of Asset with income
#### It's related with both risk-free rate and your income

#### income is money: $F_0 = (S_0 - I)e^{r_f T}$
##### I: NPV of the income(coupon)

#### income is percentage of spot price: $F_0 = S_0 e^{(r_f-q) T}$


## Examples

### Stock Indices Futures

### Futures/Forward Contracts on Currencies

### Futures on commodities

#### It have a upper bound, but not a lower bound 
#### Upper bound: $F_0 <= $

## Futures Contract Values

### Daily Contract Rest: It is daily settled 

### Margin Accounts 

## Forward Contract Values


## Options

### 2 types

#### Call option: option(right) to buy

#### Put option: option(right) to sell

### Hedging

### Speculation

### Bounds

#### American Worth More

#### Call Options

##### Upper Bounds

##### Lower Bounds(European Call)

## Binomial Model

### Binomial Tree$$\begin{array}{ccccc}&&&& S_0u,\; f_u \\[6pt] &&& \nearrow & \\[6pt] & S_0,\; f &&& \\[6pt] &&& \searrow & \\[6pt] &&&& S_0d,\; f_d \end{array}$$
#### from $S_0,\; f$ branching up to $S_0u,\; f_u$ and down to $S_0d,\; f_d$)
### Hedge ratio: $\Delta = \dfrac{f_u - f_d}{S_0u - S_0d}$
### $f = S_0\Delta - (S_0u\Delta - f_u)e^{-rT}$

## Risk-neutral Valuation

### Risk-neutral probability: $p = \dfrac{e^{rT} - d}{u - d}$

## Geometric Brownian Motion

### It is a specific Ito process
### $\Delta S = \mu S \Delta t + \sigma S \Delta z$ with $\dfrac{\Delta S}{S} \sim \phi(\mu \Delta t, \sigma^2 \Delta t)$