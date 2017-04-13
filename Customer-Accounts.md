### Customer Accounts, Statuses, and Subtypes

The terminology here doesn't necessarily match the underlying database schema; the intent here is to describe how things are used in practice.

### Statuses
Every account has a current status (normally stored in `custdata.Type`). There are four widely supported statuses:
* `PC` indicates an active owner account (presumably "preferred customer"). By default accounts with this status will be available for use at the lanes.
* `REG` indicates an active non-owner account. By default accounts with this status will be available for use at the lanes.
* `INACT` indicates an account that is temporarily inactive. By default these accounts will *not* be available for use at the lanes. An inactive account will be restored to either `PC` or `REG` status on re-activation.
* `TERM` indicates an account that is permanently inactive. By default these accounts will *not* be available for use at the lanes. These accounts can technically be re-activated just like `INACT` accounts. The separate status is just for categorization purposes.

### Subtypes
Every account also has a subtype (normally stored in `custdata.memType`). To make matters more confusing, subtype zero is reserved and behaves differently from all other subtypes.
* Subtype zero is assumed to be a non-owner account and furthermore can be used with accounts having status `REG`, `INACT`, or `TERM`.
* Non-zero subtypes should have uniform status but there can be more than one subtype per status
  * Uniform means for example you *should not* have accounts with subtype one and status `PC` while also having accounts with subtype one and status `REG`.
  * More than one subtype per status means for example all accounts with subtype one could have status `PC` and all accounts with subtype two could also have status `PC`

### De-activating & Re-activating Accounts
Making an account inactive involves three steps:
* Recording the account's current status and subtype (normally in `suspensions`)
* Log the event (normally in `suspension_history`)
* Changing the account's current status to `INACT` or `TERM` and its subtype to zero

Re-activating an account is the reverse:
* Restore the account status and subtype that were recorded when it was made inactive
* Log the event
* Remove the record of status at inactivation