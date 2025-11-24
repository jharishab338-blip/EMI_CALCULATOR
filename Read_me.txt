Overview :- 

This project is a small command‑line assistant that estimates a safe loan size and the corresponding monthly installments a user could reasonably handle based on simple financial inputs. 

It uses a basic lending model that looks at income, collateral, and affordable EMI limits rather than approving a fixed loan amount blindly.

What This Tool Does :- 

Asks for annual household income and personal savings.
Optionally considers the value of collateral such as property or gold.
Computes an upper bound on affordable EMI using a debt‑to‑income style cap.
Estimates a maximum loan size and then shows EMIs for a few different loan tenures.

Key Features :- 

EMI calculation using a standard amortization formula for fixed‑rate loans.

Dual cap on loan size: one from income, one from collateral, and the lower of the two is used.

Simple “stress test” to ensure the EMI on the theoretical maximum loan does not exceed the allowed EMI share of income.

Ready‑to‑run terminal program with guided prompts and clear text output.

Handles invalid numeric input gracefully and avoids negative or unrealistic loan suggestions.

Implemented in pure Python with only the standard library.

Core Logic :- 

EMI Calculation : EMI = P * r * (1+r)^n / ((1+r)^n - 1
where
p = principal
r = monthly interest rate
n = total months

2. Loan Eligibility Calculation

The tool calculates:
Income Loan Limit: 5 × annual income
Collateral Loan Limit: 80% of collateral
EMI Affordability: 45% of monthly income
Stress Test: checks EMI of max loan
Final loan is rounded down to nearest 1,000.

#ERROR HANDLING:

1.Invalid numeric inputs are caught using try/except
2.User is re-prompted when entering wrong values
3.Prevents negative or impossible loan outputs


The script converts the annual percentage rate into a monthly rate and uses it with the total number of months to compute a fixed monthly EMI for a given principal and tenure.
If the interest rate is set to zero, the EMI falls back to a simple principal divided by total months calculation.

Loan limit calculation
Income‑based limit: a fixed multiple of the user’s reported annual income.

Collateral‑based limit: a fixed percentage of declared collateral value (loan‑to‑value style). 

The model first takes the minimum of these two as a provisional maximum loan, then checks if the EMI for a short tenure fits inside the allowed fraction of monthly income.

If the EMI would be too high, the provisional loan is scaled down to match the EMI cap; the final figure is rounded down to the nearest thousand.

Input Validation and Safety

Every numeric field (savings, income, collateral) is parsed inside a loop with try/except, and the user is re‑asked if input is not a valid number.
Negative or impossible loan amounts are corrected to zero and reported as “no loan possible” instead of printing misleading values.Typical Output Flow
A normal run prints a personalized summary heading with the user’s name, followed by:

The maximum loan amount the tool considers reasonable under the model. [attached_file:file:1][attached_file:file:2]

The interest rate assumption and the maximum EMI considered affordable from income. [attached_file:file:1]

The individual income‑based and collateral‑based caps used in the calculation. [attached_file:file:1][attached_file:file:2]

A list of EMIs for several different tenures (for example, 5, 10, and 20 years) so the user can see how repayment changes with time. [attached_file:file:1][attached_file:file:2]

Result :-

Loan Assessment Summary for Rishabh Jha
Maximum Loan Capability: 4,000,000.00
(Annual Interest Rate: 8.5%)
Max Affordable Monthly EMI: 33,750.00
Collateral Loan Limit (80% LTV): 1,200,000.00
Income Loan Limit (5x Annual Income): 4,500,000.00
Equated Monthly Installments (EMI) for different tenures:
5 Years: EMI = 82,121.67 per month
10 Years: EMI = 49,598.21 per month
20 Years: EMI = 34,672.77 per month