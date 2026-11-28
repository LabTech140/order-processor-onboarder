# 03: Enter it in NetSuite

**Comes in:** a website order that passed step 2.
**First, ask where it came from** if they haven't said. The website order steps don't cover an emailed PO, and it isn't entered today: it goes on the check sheet for Theo ([wholesale-po.md](../wholesale-po.md)).
**Do:** enter the order, have Dana check it, then mark it for the warehouse.

## Clicks: enter the order
1. Open the NetSuite bookmark and log in.
2. In the top menu, go to **Transactions > Sales > Enter Sales Orders**.
3. **Custom Form:** pick **Tubs by Ferrin - Website Order**. This is what puts it under the right company.
4. **Customer:** type their email. If they come up, pick them. If not, click the **+** beside the box, type their name, email and phone, and click **Save**.
5. **Order #:** the website order number.
6. **Channel:** Website.
7. **Status:** leave it on **Pending Approval**.
8. **Items** tab: type the SKU, the quantity and the price, then click **Add**. Do one line at a time until they're all in.
9. **Shipping** tab: type the shipping address. **Shipping Method:** Standard.
10. **Billing** tab: type the billing address. Leave **Payment** alone. Dana adds the card.
11. **Communication** tab: in **Notes**, type what the customer wrote.
12. Click **Save**. NetSuite gives it a sales order number.

## What to watch for

| Enter | From | Watch for |
|---|---|---|
| Name | the website order | |
| **Billing address** | the website order | **Different from shipping? Enter both.** |
| **Shipping address** | the website order | This is where the tub goes |
| Email and phone | the website order | The confirmation and tracking go to this email |
| SKUs and quantities | the website order | Starts with TF and is listed in [products.md](../products.md)? If not, stop |
| Price | exactly what the website order says | Looks wrong? Stop. Don't fix it |
| Shipping method | Standard | Anything else? Stop |

**Why the addresses matter:** put the wrong billing address in and the card can be declined. Put the wrong shipping address in and a tub goes to the wrong house.

## Check
Read it back line by line against the website order. Then Dana checks these three things and adds the card. **Don't mark it Pending Fulfillment until she has:**
1. Everything matches the website order.
2. Billing and shipping are both there and both right.
3. The pieces go together, the finishes match, and there are no feet with a pedestal tub.

## Clicks: mark it for the warehouse
1. On the order, click **Edit**.
2. **Status:** change Pending Approval to **Pending Fulfillment**.
3. Click **Save**. The top of the order now says Pending Fulfillment. That's how the warehouse sees it.

## Clicks: send the confirmation, only if the order came in at 3:00 PM or later, or on a weekend
1. On the order, open the **Communication** tab and click **Email**.
2. **Template:** Tubs by Ferrin - Confirmation.
3. Check the email address, show Dana, then click **Send**.

**Goes out:** an order Dana has checked, marked Pending Fulfillment.
**Ask:** Dana. Out? [who-owns-what.md](../who-owns-what.md)
