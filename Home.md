# Selldone ERP Integration

![Selldone ERP — connect your ERP software to Selldone shops](https://raw.githubusercontent.com/selldone/erp/master/_doc/banner-erp.jpg)

This wiki explains how to connect ERP software to shops on **Selldone® Business OS**. ERP software often runs on local
machines, so instead of server-side OAuth the shop owner creates a personal, scoped **token for each shop**. Your ERP
then uses the Selldone REST API to fetch paid physical orders, move them through fulfillment and set tracking
details. Live browser demos let you try every call before writing code.

## Start here

- First time? Follow [Getting Started](Getting-Started) to create a token and fetch your first orders.
- Building the order import? Read [Orders API](Orders-API) and [Response Structure](Response-Structure).
- Building fulfillment? Read [Order Statuses](Order-Statuses) and [Tracking](Tracking).
- Want to click through it first? Open the [Demos](Demos).

## Page map

| Page | What you'll learn |
|---|---|
| [Getting Started](Getting-Started) | Prerequisites, creating a token, the first API call and the integration loop. |
| [Token Generation](Token-Generation) | The token link, localized URLs, all scopes and token management. |
| [Orders API](Orders-API) | Endpoint, query parameters, order types, pagination and incremental sync. |
| [Order Statuses](Order-Statuses) | `OrderConfirm`, `PreparingOrder`, `SentOrder`, `ToCustomer` and returned deliveries. |
| [Tracking](Tracking) | Set a tracking code and tracking URL on an order. |
| [Response Structure](Response-Structure) | Every field of orders, items, products and variants. |
| [Demos](Demos) | The three HTML demo pages and how to run them. |
| [FAQ](FAQ) | Common questions and troubleshooting. |

## Endpoints at a glance

| Action | Method | Endpoint |
|---|---|---|
| Fetch orders | `GET` | `https://api.selldone.com/shops/{shop_id}/process-center/baskets-PHYSICAL` |
| Update fulfillment state | `POST` | `https://api.selldone.com/shops/{shop_id}/process-center/baskets/{order_id}/state` |
| Report a returned delivery | `POST` | `https://api.selldone.com/shops/{shop_id}/process-center/baskets/{order_id}/delivery-returned` |
| Set tracking | `PUT` | `https://api.selldone.com/shops/{shop_id}/process-center/baskets/{order_id}/tracking` |

All requests send `Authorization: Bearer <token>`.

## Watch it

- [How it works demo](https://demo.selldone.com/demo/cm2yjk5sh32o9esgv6ckru79r)

[![Watch on YouTube](https://img.youtube.com/vi/60bsxi1BUAA/maxresdefault.jpg)](https://youtu.be/60bsxi1BUAA)

## Where it fits

ERP integrations call the shop-admin API (`api`), the same API used by the Selldone dashboard and the
[Backoffice SDK](https://github.com/selldone/backoffice-sdk). For bulk data, use [Excel](https://github.com/selldone/excel)
templates to import and [Clone Sheet](https://github.com/selldone/clone-sheet) to copy shop data into your own database.

[![Selldone open-source ecosystem](https://raw.githubusercontent.com/selldone/.github/main/profile/assets/selldone-ecosystem.jpg)](https://github.com/selldone#ecosystem)

## Related projects

| Project | Description |
|---|---|
| [Backoffice SDK](https://github.com/selldone/backoffice-sdk) ([wiki](https://github.com/selldone/backoffice-sdk/wiki)) | Admin API client for custom dashboards and integrations. |
| [Clone Sheet](https://github.com/selldone/clone-sheet) ([wiki](https://github.com/selldone/clone-sheet/wiki)) | Clone shop data into MariaDB/MySQL. |
| [Excel](https://github.com/selldone/excel) ([wiki](https://github.com/selldone/excel/wiki)) | Excel templates for bulk import. |
| [Core](https://github.com/selldone/core) ([wiki](https://github.com/selldone/core/wiki)) | Shared models, types, enums and helpers. |

## Next steps

- [Getting Started](Getting-Started)
- [Repository on GitHub](https://github.com/selldone/erp)
- [All Selldone repositories](https://github.com/selldone)
