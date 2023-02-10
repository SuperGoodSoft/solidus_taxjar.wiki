The Solidus TaxJar extension integrates with TaxJar's [reporting
feature](https://www.taxjar.com/product/reports). It does this by syncing the
information required by TaxJar when the order is shipped.

Solidus TaxJar also provides an order reporting backfill feature. This lets
you easily sync any historical orders to TaxJar. You may want to use this if you
installed this extension halfway through a tax period you intend to generate
TaxJar reports for.

This article provides information about how to use and understand the reporting
features as they're built into the Solidus TaxJar extension. _Note that this article
assumes you have already installed the Solidus TaxJar extension and connected it
to your TaxJar account using an API key._

## Important caveat about reporting old orders

If TaxJar has no record of a historical order, from before the Solidus TaxJar
extension was installed, **Solidus TaxJar cannot sync changes to that order to
TaxJar**. This means syncing an unreported order that is being refunded or
recalculated will fail. To remedy this you can use [the backfill order
interface](#Backfilling-reported-orders) to first sync the historical orders
that you may want to re-report in the future.

## Turning on reporting syncing

From the Solidus admin:

1. Use the main navigation menu to go to **Settings > Taxes**.
2. From the **Taxes** landing page, navigate to the **TaxJar Settings** tab.
3. Scroll down and check the **Transaction Sync** checkbox.
4. Press the **Update Configuration** button.
   When the page reloads, you should see a message: "TaxJar settings updated!"

<img width="1200" alt="Highlighting the 'transaction sync' configuration checkbox in the Solidus admin" src="https://user-images.githubusercontent.com/883581/218197426-36098147-6ff8-4037-8d98-4dc15e954049.png">

Any orders that were completed and shipped before reporting syncing was turned
on **will remain unsynced**. But you can use [the order reporting backfill
interface](#Backfilling-reported-orders) to sync them later.

## Sync states

Solidus TaxJar gives orders a TaxJar sync state and sync history. Solidus admin
users can quickly check whether, and when, an order has been synced to TaxJar
this way.

There are six sync states:

- **Disabled**: This indicates that the reporting sync feature is disabled. The
  state won't change until the reporting sync functionality is turned on in the
  Solidus TaxJar settings interface.
- **Pending**: This indicates that the reporting sync feature is enabled, but
  the current order has not been synced to TaxJar.
- **Processing**: This indicates that the order is currently being synced to
   TaxJar.
- **Success**: This indicates that the order has successfully been synced to
  TaxJar.
- **Error**: This indicates that there was an issue syncing the current order to
  TaxJar. In the case of an error, check the order's **TaxJar Sync History** tab
  to get more information about why the sync failed.

To view an order's sync state:

1. Navigate to the order in the Solidus admin.
2. Check the right-hand order summary pane for the **Reported to TaxJar at**
   timestamp and the **TaxJar Sync** status indicator.

<img width="1200" alt="Highlights the TaxJar information in the order summary pane" src="https://user-images.githubusercontent.com/883581/218197596-48c96706-530b-4ee5-b2af-d824fcce5ce0.png">

If you need more information about the history of the sync state, navigate to
the **TaxJar Sync History** tab for the order.

<img width="900" alt="Highlights the TaxJar Sync History tab in the Solidus admin order tabs" src="https://user-images.githubusercontent.com/883581/218197763-bbd1588d-b986-48d8-8edc-d69b3a533316.png">

<img width="1200" alt="Highlights the TaxJar Sync History tab contents" src="https://user-images.githubusercontent.com/883581/218197668-915df2f2-7469-4d0c-a324-f6fcd1aba3e6.png">

## Backfilling reported orders

If you want to sync historical Solidus orders to TaxJar for reporting purposes,
you can use the order backfill interface.

<img width="1200" alt="Shows the backfill admin interface" src="https://user-images.githubusercontent.com/883581/218197882-83903280-0c50-46e5-84e0-2e27b85fa147.png">

From the Solidus admin:

1. Use the main navigation menu to go to **Settings > Taxes**.
2. From the **Taxes** landing page, navigate to the **TaxJar Backfill** tab.
3. Enter a start date, an end date, and press the **Backfill Transactions**
   button to start a backfill batch.

Depending on the amount of orders in the batch, it may take some time to
complete to backfill process. But you can view the orders to be synced and the
current progress by clicking the **✏️ Edit** button next to the in-progress
backfill batch.
