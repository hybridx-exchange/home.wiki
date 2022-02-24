# 1. What is Hybridx
Hybridx is a decentralized exchange built by extending the functionality of Uniswap V2 while supporting AMM and order books
# 2. Features of Hybridx
### Liquidity pool
Retains the original exchange and liquidity mining functions of Uniswap V2
### Order Book
Supports creating order books on existing token pairs and performing pending orders and spot trades
### Liquidity Sharing
The market price is based on the price of the liquidity pool, and the liquidity pool and order book share liquidity
### Flexible pending order fees
* A certain percentage of the agreement fee will be charged for the pending order. Part of the agreement fee is left in the order book contract and distributed to the community, and part of the agreement fee is directly transferred to the order taker to subsidize its gas consumption
* The charging ratio of the protocol fee and the protocol fee sharing ratio can be adjusted or closed to support different types of token pair transactions
# 3. Ecology of Hybridx
![ecosystem-participants](images/ecosystem-participants.png)
# 4. The principle of Hybridx
### Token Pairs
A token pair consists of two different tokens, at the time of order book creation, one token is defined as the base token and the other is defined as the quote token
### Order
* Order types are divided into limit orders and market orders
* The status of a limit order can be no deal or partial deal
* A market order is a fully filled limit order
* The contract will only save unfilled or incomplete limit orders
## price
### Price Definition
* Each token pair has an LP price, which is equal to the amount of quote tokens in the liquidity pool divided by the amount of base tokens
* Each transaction will generate a transaction price, and the transaction price is determined by the ratio of the amount
 of input tokens to the amount of output tokens in a transaction
* Each order will have an expected price, which is determined by the amount of tokens input in the order and the
 amount of outputs after the order is fully filled
### Price formula
Assuming that the number of tokenA (base tokens) in LP is x, the number of tokenB (quote tokens) is y, the current LP
 price is P0=y/x, and the input of tokenA and the output of tokenB when the price of LP is changed from P0 to P1 Calculated as follows:
![hybridx-amm](images/hybridx-amm.jpg)
## exchange process
We define the transaction completed by calling the Uniswap V2 Swap interface as exchange
> The following takes TEST/USDC as an example to illustrate the exchange process (the situation that the LP price does not exceed the order price after the exchange is consistent with the behavior of Uniswap V2 exchange, and will not be discussed here)
### Swap the LP price to equal the order price
1. Preconditions
* TEST is the benchmark token
* USDC is the denominated token
* The agreement rate is 0.3%, the GAS subsidy rate is 50%, and the agreement fee includes the agreement fee and the GAS subsidy fee
* The amount of TEST tokens in the liquidity pool is 5 ether (1 ether = 1000000000000000000 wei)
* The amount of USDC tokens in the liquidity pool is 10 ether
* There is a buy order with a price of 1 and a quantity of 1 ether on the order book
* There is a sell order with a price of 3 and a quantity of 1 ether on the order book
2. Sell order processing
![swap-test-to-usdc-1](images/1-1.png)
![swap-test-to-usdc-2](images/1-2.png)
* Enter 3 ether TEST, that is, the user sells TEST tokens with an amount of 3 ether
* According to the price formula, to change the LP price from 2 to 1, you need to input TEST of 2.074179765993714053 ether, while outputting USDC of 2.925820234006285945 ether
* The remaining 0.925820234006285947 ether amount of TEST will be matched with the buy order with the price of 1 in the order book. After the transaction, you can get 0.928597694708304804 ether in USDC (including 0.15% GAS subsidy)
* The amount reduced in the order is (0.928597694708304804 + 0.001388730351009428) ether USDC (including 0.3% protocol fee, of which 0.001388730351009428 ether USDC is the protocol fee)
* The amount of USDC remaining in the order is 0.070013574940685768 ether, the order price is still 1, and the order owner gets 0.925820234006285947 ether TEST tokens
* The amount of TEST tokens in the liquidity pool is 7.074179765993714053 ether
* The amount of USDC tokens in the liquidity pool is 7.074179765993714055 ether
* LP price equals 7.074179765993714055/7.074179765993714053 >= 1
* The transaction price is equal to (2.925820234006285945 + 0.928597694708304804) / 3 = 1.284805976238196916
3. Purchase order processing
![swap-usdc-to-test-1](images/2-1.png)
![swap-usdc-to-test-2](images/2-2.png)
* Enter 4 ether USDC, that is, the user buys TEST tokens worth 4 ether USDC
* According to the price formula, to change the LP price from 2 to 3, you need to input USDC of 2.250825417403555356 ether, while outputting TEST of 0.916391527532148214 ether
* The remaining 1.749174582596444644 ​​ether amount of USDC will be matched with the sell order with the price of 3 in the order book. After the transaction, you can get 0.584807368781411325 ether of TEST (including 0.15% GAS subsidy)
* The amount reduced in the order is (0.584807368781411325 + 0.000874587291298222) ether TEST (including 0.3% protocol fee, of which 0.000874587291298222 ether TEST is the protocol fee)
* The amount of TEST remaining in the order is 0.414318043927290453 ether, the order price is still 3, the order owner gets 1.749174582596444644 ​​ether USDC tokens
* The amount of TEST tokens in the liquidity pool is 4.083608472467851786 ether
* The amount of USDC tokens in the liquidity pool is 12.250825417403555356 ether
* LP price equals 12.250825417403555356/4.083608472467851786 <= 3
* The transaction price is equal to 4 / (0.916391527532148214 + 0.584807368781411325) = 2.664536997610814261
### Swap LP price above order price
During the exchange process, when the LP price exceeds the pending order price, first exchange the LP price to the pending order price, then take the order, and then continue to exchange and take the order until all the input tokens are consumed.
## transaction process
### Unfilled limit order
* When the price of the pending order is within the LP price range (buy limit price <= LP price, sell limit price >= LP price), user orders of the same price will be placed in the order queue of the order book in the order of first come, first served, with different prices. Orders are sorted by price and placed in the price list. User funds are hosted in the order book contract. When the user cancels the order, the user funds will be returned to the user's account. The exchange process or other orders may trigger the order to be filled, and a certain percentage will be charged when the order is filled. The agreement fee of , after the order is filled, the user will receive another token at the pending order price
![add-limit-order-1](images/3-1.png)
![add-limit-order-2](images/3-2.png)
### Partially filled limit order
* When the pending order price is outside the price range of LP (buy limit order > LP price, sell limit order < LP price), first exchange the LP price to the order closest to the LP price in the opposite direction, eat the order, and then continue to exchange to The next order that is closest to the LP price, eat the order until the LP price is equal to the pending order price, and then use the remaining number of tokens to generate a limit order at the pending order price in the order book
![take-limit-order-1](images/4-1.png)
![take-limit-order-2](images/4-2.png)
### All filled limit orders
When the pending order price is outside the price range of LP (buy limit price > LP price, sell limit price < LP price), first exchange the LP price to the order closest to the LP price in the opposite direction, eat the order, and then continue the exchange Go to the next order closest to the LP price, and eat the order until all the input is consumed. At this time, no limit order will be generated on the order book.
# 5. Operation of Hybridx
### Liquidity Management
### exchange
### trade