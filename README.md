# Bond Pricing and Portfolio Replication

I started this project while taking Columbia University's Introduction to Financial Engineering and Risk Management course on Coursera. I wanted to put what I was learning into practice by implementing the mathematical models in Python.

When I got to bond replication, I realised that it could be formulated as a constrained optimisation problem. I was already familiar with Lagrangian optimisation and KKT conditions from my background in electrical engineering and power system analysis, so I thought it would be interesting to apply the same methods to a financial problem.

For this project, I considered the perspective of a bond trading firm that wants to evaluate bond prices, minimise investment costs and identify potential arbitrage opportunities in the market.

## Bond Pricing and Valuation

The first part of the project focuses on determining whether a bond is fairly priced based on a required yield to maturity.

The following bond parameters were assumed:

- Face value: 1,000
- Annual coupon rate: 5%
- Remaining time to maturity: 2 years
- Payment frequency: Semi-annual
- Required yield to maturity: 6%

The question here is how much the firm should be willing to pay for the bond to achieve a yield to maturity of 6%, given that the original coupon rate is fixed at 5%.

To calculate this, the model generates the future cash flows of the bond, including the coupon payments and the repayment of the face value at maturity, and discounts them to their present values using the required yield.

By comparing the calculated price with the current market price, the firm can determine whether the bond is overpriced, underpriced or fairly priced relative to its required yield and use this information when making trading decisions.

**Results:**

- Calculated bond price: 981.41
- Market price: 1020
- Price difference: 38.59
- Conclusion: The bond is overpriced relative to the required yield.

## Bond Replication and Arbitrage

For the second part, I wanted to see whether the firm could achieve the same financial outcome as purchasing a particular bond, but at a lower investment cost.

Instead of purchasing the target bond directly, the analysis identifies the cheapest combination of other bonds available in the market that would generate exactly the same cash flows at each payment date.

This can help the firm reduce its investment costs or identify potential arbitrage opportunities by exploiting price differences between financially equivalent portfolios.

I formulated this as an optimisation problem where the objective is to minimise the total cost of purchasing the bonds, while making sure that the cash flows match those of the target bond at every payment date.

**Objective function:**

Minimise pᵀx

**Constraints:**

Ax = T

x ≥ 0

Where:

- A is the cash-flow matrix of the available bonds.
- p is the vector of bond prices.
- x is the quantity purchased of each bond.
- T is the target cash-flow vector.

The quantities must be non-negative, as short selling is not considered within the replicating portfolio.

## Optimisation Method

To solve the problem, I used the Lagrangian method and Karush–Kuhn–Tucker (KKT) conditions.

I also used bitmask enumeration to go through different combinations of available bonds and determine which bonds should be included in the portfolio.

For each eligible combination, the code:

1. Identifies the active bonds and constructs the corresponding cash-flow matrix and price vector.
2. Constructs the Lagrangian using the objective function and cash-flow constraints.
3. Calculates the partial derivatives of the Lagrangian to obtain the stationarity equations.
4. Solves the resulting system of equations using SymPy to determine the bond quantities and Lagrange multipliers.
5. Checks primal feasibility, dual feasibility and complementary slackness to verify that the KKT conditions are satisfied.
6. Reconstructs the full portfolio, assigning zero quantities to inactive bonds.
7. Calculates the total investment cost and keeps track of the cheapest valid solution.

The replication cost is then compared with the market price of the target bond to determine the potential cost savings and identify whether an arbitrage opportunity exists.

## Example

To test the optimisation model, I used three available bonds with cash flows across three payment dates.

| Bond        | Date 1 | Date 2 | Date 3 | Market Price |
| ----------- | -----: | -----: | -----: | -----------: |
| Bond 0      |     50 |   1050 |      0 |          980 |
| Bond 1      |     20 |   1020 |      0 |         1000 |
| Bond 2      |      0 |     40 |   1040 |         1010 |
| Target Bond |     70 |   2110 |   1040 |         3200 |

The optimal solution is to purchase one unit of each available bond.

**Results:**

- Optimal bond quantities: [1, 1, 1]
- Replication cost: 2990
- Target bond market price: 3200
- Price difference: 210

In this example, the firm could receive exactly the same future cash flows while spending 210 less on its initial investment.

Alternatively, the firm could exploit this price difference by short selling the target bond for 3200 and purchasing the replicating portfolio for 2990.

Since the cash flows generated by the replicating portfolio exactly match the future payment obligations of the short position, the firm could generate an upfront arbitrage profit of 210 without having to predict future bond prices, assuming no transaction costs, borrowing costs or differences in credit risk.

## Libraries and Tools Used

- Python
- NumPy — matrix operations, portfolio reconstruction and numerical calculations.
- SymPy — symbolic differentiation and solving the Lagrangian system of equations.

## Running the Code

Install the required Python libraries if they are not already installed:

```bash
pip install numpy sympy
```

The bond parameters, market prices, available bonds and target cash flows can be changed directly in the code to test different scenarios.
