# Getting Started

This page walks you through the minimum steps to connect an ERP system to a Selldone shop: create a token, make the
first API call and set up the order sync and fulfillment loop.

## Prerequisites

- A Selldone account with access to the shop you want to connect. You must be **logged in to Selldone** when you open
  the token link.
- The shop ID.
- An HTTP client in your ERP (or `curl` for testing).

## 1. Create a token

Open this link in a browser while logged in to Selldone:

```text
https://selldone.com/auth/erp?scopes[]=selldone:identification&scopes[]=backoffice:shop:read&scopes[]=backoffice:order:read&scopes[]=backoffice:order:write&scopes[]=backoffice:product:read&scopes[]=backoffice:category:read
```

1. Select the shop.

   ![Select Shop](https://raw.githubusercontent.com/selldone/erp/master/_doc/select-shop.png)

2. Copy the token from the next page and store it securely in your ERP.

   ![Token Page](https://raw.githubusercontent.com/selldone/erp/master/_doc/show-token.png)

Need other permissions? See [Token Generation](Token-Generation) for all scopes.

## 2. Fetch orders

```bash
curl -g "https://api.selldone.com/shops/{shop-id-here}/process-center/baskets-PHYSICAL?offset=0&limit=10&sortDesc=true&statuses[]=Payed&with[]=items&with[]=buyer&with[]=products" \
     -H "Authorization: Bearer <token>" \
     -H "Accept: application/json"
```

The same call in JavaScript (this is what the [Fetch Orders demo](https://selldone.github.io/erp/orders-list.html) does):

```js
const shopId = 12345;
const token = "<token>";

const url = `https://api.selldone.com/shops/${shopId}/process-center/baskets-PHYSICAL?offset=0&limit=10&sortDesc=true&statuses[]=Payed&with[]=items&with[]=buyer&with[]=products`;

const response = await fetch(url, {
  method: "GET",
  headers: {
    Authorization: `Bearer ${token}`,
    Accept: "application/json",
  },
});

const { orders, total } = await response.json();
console.log(`Fetched ${orders.length} of ${total} orders`);
```

Each order contains `id`, `status`, `delivery_state`, `receiver_info`, `items` (with `product` and `variant`), `buyer`
and more. See [Response Structure](Response-Structure).

## 3. Build the integration loop

A typical ERP integration repeats these steps:

1. **Import new and changed orders** with the [Orders API](Orders-API). Store the time of your last sync and pass it as
   `updated_at` next time.
2. **Confirm** the items you can fulfill with `OrderConfirm`.
3. **Prepare** the shipment with `PreparingOrder` (send the package details in `delivery_info`).
4. **Ship** with `SentOrder`, then [set tracking](Tracking).
5. Optionally mark the order as delivered with `ToCustomer`, or report a failed delivery with `delivery-returned`.

Each state must follow the previous one. Details and examples: [Order Statuses](Order-Statuses).

## 4. Manage the token

View and revoke tokens at [selldone.com/developer/access](https://selldone.com/developer/access).

## Next steps

- [Orders API](Orders-API)
- [Order Statuses](Order-Statuses)
- [Demos](Demos)
- [FAQ](FAQ)
