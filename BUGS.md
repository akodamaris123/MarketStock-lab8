## Bug 1: low-stock list
Cause: isLow used < instead of <=, so a product exactly at its alert level (Spaghetti, 5 of 5) was not flagged.
Fix: changed the comparison to <=.