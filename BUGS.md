## Bug 1: low-stock list
Cause: isLow used < instead of <=, so a product exactly at its alert level (Spaghetti, 5 of 5) was not flagged.
Fix: changed the comparison to <=.
## Bug 2: credit sale
Cause: recordSale never called customerRepo.addToBalance, so a credit sale was saved but the customer's balance stayed the same (Pa Ebai stayed at 4500).
Fix: added customerRepo.addToBalance(customerId, total) after findOrCreate in the credit block.
## Bug 3: daily profit
Cause: profitForDate summed unit_price * quantity, so the report showed revenue instead of profit.
Fix: changed the sum to (unit_price - unit_cost) * quantity, which is selling price minus buying price.