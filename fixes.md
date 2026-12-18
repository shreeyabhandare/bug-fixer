PyKart API – Bug Fixes

Ticket 1: Products List
Bug: The  list called name was created inside the loop, so old product names were getting removed.
Fix: Moved the list outside the loop.
Learning: Lists and loops.

Ticket 2: Cart Total
Bug: The total was getting replaced instead of adding all product prices.
Fix: Used "total = total+(price * quantity")
Learning: Variables and arithmetic operators.

Ticket 3: Price Table
Bug: The last quantity was missing from the price table.
Fix: Added "+1" to the range.
Learning: Range function.

Ticket 4: Sale Countdown
Bug: The countdown was not working properly for different starting numbers.
Fix: Used "range(start, 0, -1)" to count backwards.
Learning: For loops and range.

Ticket 5: Masked Phone Number
Bug: The code was hiding the wrong number of digits.
Fix: Used "len(phone) - 4" to show only the last four digits.
Learning: Strings and len().

Ticket 6: Buy Within Budget
Bug: The code was allowing one extra purchase even when it crossed the budget.
Fix: Checked "spent + price <= budget" before buying.
Learning: While loops and conditions.

Ticket 7: In-Stock Products
Bug: The loop was stopping when it found a product with zero stock.
Fix: Used "continue" instead of "break".
Learning: Loop control.

Ticket 8: Product Search
Bug: The loop was stopping at the wrong place because of incorrect indentation.
Fix: Moved "break" inside the if condition.
Learning: If conditions, loops and indentation.

Ticket 9: Recently Bought
Bug: The set was not storing product names correctly.
Fix: Used "unique.add()" to add product names to the set.
Learning: Sets.

Ticket 10: Products per Category
Bug: The category count was not increasing correctly.
Fix: Used "1" for a new category and "+= 1" for an existing category.
Learning: Dictionaries and conditions.

