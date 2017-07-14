### Basics
[[images/coupon/coupon-basics.png]]
Info that's common to all coupons

* **UPC** can be entered or scanned at the lane to ring up the coupon
* **Label** will appear onscreen, on receipts, and in the cashier's list of available coupons. By convention labels ending with an asterisk (*) are omitted from the cashiers list to keep its size manageable.
* Limit is the number of times the coupon can be used. 
  * On member-only coupons this is a *per-month* limit
  * On coupons that do not require a member number this is a *per-transaction* limit
* **Begins** is the first day a coupon is available for redemption.
* **Expires** is the last day a coupon is available for redemption.
* **Member-only** requires a valid owner number before the coupon can be applied.
* **Auto-apply** can, in conjunction with enabling AutoCoupon on the lane side, apply a coupon automatically when the requirements are met.
* **Department** is the department number that will be assigned to the coupon itself. This is usually an accounting detail if e.g. some coupons are considered promotions while others are considered member benefits.

This is not an exhaustive list of possible configurations. Not all permutations of minimum and discount types work sensibly together. Testing coupons before distributing copies to the public is strongly recommended.

---

### 5% Off a Transaction
[[images/coupon/5-percent.png]]

* No minimum means this coupon does not require any specific conditions be met to use the coupon
* End of Transaction means the coupon *should be added at the end of the transaction*. The value of the coupon is based on the transaction total at the time the coupon is applied.

---

### $5 Off a Transaction of $25 or more
[[images/coupon/5-off-25.png]]

* The minimum means the customer must purchase at least $25 worth of items to use the coupon. Note this is a *pre-tax* total of $25.
* The flat discount means the coupon will always be worth exactly $5.00.

---

### 50% off on a Qualifying Item
[[images/coupon/half-off-qualifier.png]]

* This coupon requires an associated list of items. The QUALIFIER/DISCOUNT/BOTH type does not matter.
* The minimum means the customer must purchase at least one qualifying item to use the coupon.
* The quantity discount means the coupon will be valued at 50% of the price of the *cheapest* qualifying item.

---

### $1 off with a Qualifying Item
[[images/coupon/dollar-off-qualifier.png]]

* This coupon requires an associated list of items. The QUALIFIER/DISCOUNT/BOTH type does not matter.
* The minimum means the customer must purchase at least one qualifying item to use the coupon.
* The flat discount means the coupon will always be worth $1.00.

---

### $1 off All Qualifying Items
[[images/coupon/dollar-off-all.png]]

* This coupon requires an associated list of items. The QUALIFIER/DISCOUNT/BOTH type does not matter.
* The minimum means the customer must purchase at least one qualifying item to use the coupon.
* The per-item discount means the coupon will be worth $1.00 times the number of qualifying items. This will scale appropriately with by-weight items.

---

### Buy One Get One on Qualifying Items
[[images/coupon/single-bogo.png]]

* This coupon requires an associated list of items. The QUALIFIER/DISCOUNT/BOTH type does not matter.
* The minimum means the customer must purchase at least two qualifying items to use the coupon.
* The quantity discount of one means the cheapest qualifying item will be free.

---

## BOGO with Two Sets of Items
[[images/coupon/mixed-bogo.png]]

* This coupon requires an associated list of items. In this case the QUALIFIER/DISCOUNT/BOTH type does matter.
* The minimum means the customer must purchase at least one item with type QUALIFIER (or BOTH)
* With a mixed minimum the customer must also purchase at least one item with type DISCOUNT (or BOTH).
* The quantity discount will make the cheapest item with type DISCOUNT free.

---

### $2 off a $10 Purchase in Select Departments
[[images/coupon/dept-spend.png]]

* This coupon requires an associated list of departments.
* The minimum means the customer must purchase at least $10 from associated departments
* The flat discount is always $2.00

---

### 10% off Purchase in Select Departments
[[images/coupon/dept-percent.png]]

* This coupon requires an associated list of departments.
* The minimum means the customer needs 10 items (or 10 lbs in by-weight departments) to use the coupon
* The 10% discount will apply to all discountable items in the associated departments.