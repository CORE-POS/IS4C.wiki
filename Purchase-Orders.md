Purchase Orders are orders that have been or will be submitted to vendors. Purchase orders will either have a status of Pending or Placed.

[[images/pi/list-of-purchase-orders.png]]

Pending and Placed orders are separate tabs on the list of all orders. The default view shows orders from the last 30 days
for the current store but other months & years can be selected to view older orders. The green marking indicates an purchase
order than contains special order item(s).

### Pending Purchase Orders
A pending purchase order is an order that has not yet been submitted to the vendor. A pending purchase order:
* Can be edited to add items, remove items, or change quantities.
* Can be deleted
* Does not count toward current inventory levels

[[images/pi/pending-po.png]]

The pending status will change to placed on checking the box for Placed. The Send via Email option appears if an email address is on-file for the vendor. This will also mark the order as placed (as well as sending it to the vendor by email).

Quantities can be adjusted directly on this screen via the up/down arrows in the Cases column. For more extensive editing click Add Items.

[[images/pi/add-item-by-scan.png]]

The UPC/SKU view is intended to work on smaller screen mobile devices and with barcode scanners. Each time a UPC/SKU is scanned the number of cases increases by one. It can be adjusted from there to any amount. The behavior matches that of many in-aisle ordering tools where you can e.g. order two cases of something by scanning its tag twice.

[[images/pi/bulk-edit-po.png]]

Alternately the Item List view provides a table to adjust any and all quantities in the order as well as add arbitrary items. Setting the number of cases here to zero will remove the item from the order entirely.

### Placed Purchase Orders
A placed purchase order is an order that has been submitted to the vendor. A placed purchase order:
* Can no longer be edited or deleted
* Counts toward current inventory levels as soon as it is marked placed
* Can be received. Receiving an order accounts for differences in the quantity that was requested and the quantity that shipped.

[[images/pi/pending-po.png]]

The red highlighting in this view indicates an item whose received quantity is less than the ordered quantity. The available options are also different.
Alter Codings can correct any line items that POS coded incorrectly. Transfer Order can send the entire order to a different store; in practice this hasn't been used much. Receive Order is the most important option here as it impacts the accuracy of inventory tracking.

[[images/pi/receive-by-item.png]]

Individual items can be received by scanning their SKU (or UPC). The quantity here is in individual units. In the example the 1x6 in quantity ordered means one case of six units. If the invoice cost is different than the estimated cost that can be adjusted here as well.

[[images/pi/receive-by-all.png]]

Alternately click All when receiving via SKU to switch to a table of all items in the order. Again the quantity received is in individual units.
