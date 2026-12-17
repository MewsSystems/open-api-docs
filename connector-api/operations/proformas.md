<!-- AUTOMATICALLY GENERATED, DO NOT MODIFY -->
# Proformas

## Get all proformas

> ### Restricted!
> This operation is currently in beta-test and as such it is subject to change.

Returns proformas. A proforma is a preliminary invoice issued to an account for a `Bill` before the bill is closed. Only proformas issued while the feature was enabled by Mews for the enterprise are returned; proformas issued before that, and at enterprises where it was never enabled, are not. Note this operation uses [Pagination](../guidelines/pagination.md) and supports [Portfolio Access Tokens](../concepts/multi-property.md).

### Request

`[PlatformAddress]/api/connector/v1/proformas/getAll`

```javascript
{
  "ClientToken": "E0D439EE522F44368DC78E1BFB03710C-D24FB11DBE31D4621C4817E028D9E1D",
  "AccessToken": "C66EF7B239D24632943D115EDE9CB810-EA00F8FD8294692C940F6B5A8F9453D",
  "Client": "Sample Client 1.0.0",
  "BillIds": [
    "ea087d64-3901-4eee-b0b7-9fce4c58a005"
  ],
  "EnterpriseIds": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "4d0201db-36f5-428b-8d11-4f0a65e960cc"
  ],
  "Limitation": {
    "Count": 100
  }
}
```

| Property | Type | Contract | Description |
| :-- | :-- | :-- | :-- |
| `ClientToken` | string | required | Token identifying the client application. |
| `AccessToken` | string | required | Access token of the client application. |
| `Client` | string | required | Name and version of the client application. |
| `EnterpriseIds` | array of string | optional, max 1000 items | Unique identifiers of the Enterprises. If not specified, the operation returns data for all enterprises within scope of the Access Token. |
| `ProformaIds` | array of string | optional, max 100 items | Unique identifiers of the `Proformas`. |
| `BillIds` | array of string | optional, max 100 items | Unique identifiers of the `Bills` the proformas were issued for. |
| `AccountIds` | array of string | optional, max 100 items | Unique identifiers of the accounts (`Customers` or `Companies`) the proformas are issued to. |
| `Limitation` | [Limitation](../guidelines/pagination.md#limitation) | required | Limitation on the quantity of data returned and optional Cursor for the starting point of data. |

### Response

```javascript
{
  "Proformas": [
    {
      "Id": "5b0a7f3e-2c4d-4e1a-9f6b-3d8c1a2e7b90",
      "EnterpriseId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "BillId": "ea087d64-3901-4eee-b0b7-9fce4c58a005",
      "AccountId": "fadd5bb6-b428-45d5-94f8-fd0d89fece6d",
      "Number": "42",
      "Amount": {
        "Currency": "EUR",
        "Value": 250
      },
      "CreatedUtc": "2026-11-02T10:15:00Z",
      "IsSent": true,
      "DueUtc": "2026-11-16T23:00:00Z",
      "VariableSymbol": "2026110042",
      "PurchaseOrderNumber": "PO-7781"
    }
  ],
  "Cursor": "5b0a7f3e-2c4d-4e1a-9f6b-3d8c1a2e7b90"
}
```

| Property | Type | Contract | Description |
| :-- | :-- | :-- | :-- |
| `Proformas` | array of [Proforma](proformas.md#proforma) | required, max 1000 items | The proformas. |
| `Cursor` | string | optional | Unique identifier of the last returned proforma. This can be used in `Limitation` in a subsequent request to fetch the next batch of proformas. |

#### Proforma

| Property | Type | Contract | Description |
| :-- | :-- | :-- | :-- |
| `Id` | string | required | Unique identifier of the proforma. |
| `EnterpriseId` | string | required | Unique identifier of the enterprise that issued the proforma. |
| `BillId` | string | required | Unique identifier of the `Bill` the proforma was issued for. |
| `AccountId` | string | required | Unique identifier of the account (`Customer` or `Company`) the proforma is issued to. |
| `Number` | string | required | Number of the proforma, taken from a proforma `Counter` of the enterprise when the proforma is issued. Not guaranteed to be unique within the enterprise. |
| `Amount` | [Currency value (ver 2023-02-02)](_objects.md#currency-value-ver-2023-02-02) | required | Amount the proforma asks the account to pay, including tax (gross): the items on the `Bill` less the payments already made. Negative when the proforma is a refund to the account. |
| `CreatedUtc` | string | required | Date and time of the proforma creation in UTC timezone in ISO 8601 format. |
| `IsSent` | boolean | required | Whether the proforma has been sent by email from Mews. Proformas printed or downloaded are not marked as sent. |
| `DueUtc` | string | optional | Due date and time of the proforma in UTC timezone in ISO 8601 format. |
| `VariableSymbol` | string | optional | Variable symbol of the proforma. |
| `PurchaseOrderNumber` | string | optional | Number of the purchase order from the buyer. |
