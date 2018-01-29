Base Counts are the starting point of inventory tracking. An item must have a base count to track inventory levels although the base count may be zero. All tracking is relative to the most recent count for an item. When you enter a new count, the system starts over and works from that number.

Counts have a companion field, Pars. Both are given in individually salable units of an item. The count is how many items are currently present where as the par is how many items **should be** kept in stock to meet demand. The fields are kept together because when someone is entering a new count they've most likely just reviewed the on-shelf inventory and can decide whether currently targeted inventory levels are high, low, or still correct.

### Entering Counts

[[images/pi/counts-by-vendor.png]]

The first way to enter counts is per-vendor. This view of counts shows items in a table with detail on all inventory-related activity. Enter new counts for one or more items to update counts. You can update just the par by entering a new par with a blank count value. However the reverse is not true. A new count must be accompanied by a non-blank new par. The new par will default to matching the current par.

[[images/pi/counts-by-item1.png]]

[[images/pi/counts-by-item2.png]]

The second way to enter counts is per-item. Enter a UPC or SKU to look up an item's current counts and par, then enter a new count and/or par. This method is intended for use with a mobile device with a smaller screen and ideally some kind of barcode scanner.

### Aliases
If an item is purchased in one size but sold in multiple sizes, counts and pars are given in the smallest unit. For example, if Emergen-C is sold by the box and by the individual packet, counts and pars are given in individual packets. These type of items are managed as Aliases under Manage Vendors. [[Aliases Example]]
