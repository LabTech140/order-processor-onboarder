# 05: Book the freight

**Use this when there's a tub on the order.** No tub? Use [05_book-ground.md](05_book-ground.md).

**Comes in:** a fulfilled website order with a fulfillment number.
**First, ask** where it came from and whether it's on the Fulfilled list, if they haven't said. A new or "different" order means asking again: the last one's details don't carry over. The website order steps don't cover an emailed PO. A dealer's order is Theo's: he books it.
**Stop if** they want a date, a rush, a faster service, a guaranteed delivery or the customer's own carrier. Dana books those. **Also stop if** the pieces don't pass [the fit check](../products.md#the-fit-check), like a tub with holes and a faucet but no deck mounts. Stop there. Don't type a weight or get a quote. Take it to Dana, who calls the customer.
**Do:** Kuebix isn't connected to NetSuite, so you type it in. Quote it, show Dana, book it, then record it.

## Clicks: create the shipment
1. Open the Kuebix bookmark and log in.
2. In the left menu, click **Shipments**, then **New Shipment**.
3. **Mode:** pick **Freight**.
4. **Reference #:** the fulfillment number.
5. **Origin:** pick **Ferrin Dock** from the list.
6. **Destination:** type the customer's name, shipping address and phone.
7. **Delivery Services:** for a house, tick **Residential** and **Liftgate**. A business, a job site or a loading dock? Stop and ask Dana what to tick.
8. Click **Add Item**. Type the whole SKU off the order, TF included: the package's if it's a package, or the tub's if it's loose pieces. The plumbing inside doesn't get its own line. Quantity 1, package type **Crate**, then the weight and size from [products.md](../products.md#what-to-type-in-kuebix). Leave **Class** as it fills in.
9. Click **Save Shipment**.

## Clicks: get the quote
1. Click **Get Rates**.
2. Click the **Cost** column so the cheapest is on top.
3. Pick the cheapest one that says **Standard**. **Don't book it yet.**
4. Show Dana the address, the weight, the size and the quote you picked.

## Clicks: book it, once Dana has okayed it
1. Click **Book Shipment**, then **Confirm**. It now says **Booked**.
2. Write down the **price** and the **tracking number**.
3. Click **Print BOL**, print two copies, and take them to Ray.

## Clicks: put it in NetSuite
1. Open the order, then the **Related Records** tab, and click the fulfillment number.
2. Click **Edit**.
3. **Packages** tab: type the tracking number in **Tracking #** and the price in **Freight Cost**.
4. Click **Save**.

**Goes out:** a booked shipment, with its price and tracking in NetSuite.
**Check:** Dana okayed it before you booked, and the price and tracking in NetSuite match Kuebix. If you get no rates, stop.
**Why cheapest:** retail shipping is already in the price. Dana picks a faster one when a customer needs it.
**Ask:** Dana for the quote or booking, Ray for a weight, a size or the truck. Out? [who-owns-what.md](../who-owns-what.md)
