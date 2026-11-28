# 05: Book a ground shipment

**Use this when there's no tub on the order.** Plumbing by itself ships FedEx Ground or UPS Ground. Any tub on the order? Use [05_book-freight.md](05_book-freight.md), and the plumbing rides inside it.

**Comes in:** a fulfilled website order with a fulfillment number.
**First, ask** where it came from and whether it's on the Fulfilled list, if they haven't said. A new or "different" order means asking again: the last one's details don't carry over. The website order steps don't cover an emailed PO. A dealer's order is Theo's: he books it.
**Stop if** they want a date, a rush, express (overnight, 2 day, 3 day), a guaranteed delivery, or their own FedEx or UPS account. Dana books those. **Also stop if** the pieces don't pass [the fit check](../products.md#the-fit-check), like finishes that don't match. Stop there. Don't type a weight or get a quote. Take it to Dana, who calls the customer.
**Do:** Kuebix isn't connected to NetSuite, so you type it in. Quote it, show Dana, book it, then record it.

## Clicks: create the shipment
1. Open the Kuebix bookmark and log in.
2. In the left menu, click **Shipments**, then **New Shipment**.
3. **Mode:** pick **Small Package**.
4. **Reference #:** the fulfillment number.
5. **Origin:** pick **Ferrin Dock** from the list.
6. **Destination:** type the customer's name, shipping address and phone.
7. **Delivery Services:** for a house, tick **Residential**. A business? Stop and ask Dana. Never tick Liftgate.
8. Click **Add Package**. Type the whole SKU off the order, TF included, then its weight and size from [products.md](../products.md#plumbing). Do this once for every box.
9. Click **Save Shipment**.

Did Ray's team put more than one piece in a box? Ask Ray for that box's weight and size and use those.

## Clicks: get the quote
1. Click **Get Rates**.
2. Click the **Cost** column so the cheapest is on top.
3. Pick the cheapest one that says **FedEx Ground** or **UPS Ground**. **Don't book it yet.**
4. Show Dana the address, the boxes and the quote you picked.

## Clicks: book it, once Dana has okayed it
1. Click **Book Shipment**, then **Confirm**. It now says **Booked**.
2. Write down the **price** and the **tracking number**. Each box has its own number.
3. Click **Print Labels**. You get one for each box. Take them to Ray.

## Clicks: put it in NetSuite
1. Open the order, then the **Related Records** tab, and click the fulfillment number.
2. Click **Edit**.
3. **Packages** tab: type each tracking number in **Tracking #**, one line for each box, and the price in **Freight Cost** on the first line.
4. Click **Save**.

**Goes out:** a booked shipment, with its price and tracking in NetSuite.
**Check:** Dana okayed it before you booked, there's a label and a tracking number for every box, and NetSuite matches Kuebix. If you get no rates, stop.
**Don't** promise a delivery date.
**Ask:** Dana for the quote or booking, Ray for a box, its weight or its size. Out? [who-owns-what.md](../who-owns-what.md)
