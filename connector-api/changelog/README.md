# Changelog

{% updates format="full" %}
{% update date="2026-12-21" %}

## December 2026 changes

- [Get all bills](../operations/bills.md#get-all-bills):
- [Add bill](../operations/bills.md#add-bill):
- [Update bills](../operations/bills.md#update-bills) (restricted operation):
- [Close bill](../operations/bills.md#close-bill):
- [Reissue bill](../operations/bills.md#reissue-bill):
- [Get all commands by ids](../operations/commands.md#get-all-commands-by-ids):
- [Get all fiscal machine commands](../operations/commands.md#get-all-fiscal-machine-commands) (restricted operation):
  - Extended [Bill](../operations/bills.md#bill) and [Bill (ver 2025-06-23)](../operations/commands.md#bill-ver-2025-06-23) response objects respectively with optional `FiscalInformation` property ([Bill German XRechnung fiscal information](../operations/bills.md#bill-german-xrechnung-fiscal-information)).
- [Reissue bill](../operations/bills.md#reissue-bill):
  - The operation is no longer restricted or in beta.
- [Get all order items](../operations/orderitems.md#get-all-order-items):
  - Extended [Order item](../operations/orderitems.md#order-item) response object with optional `SplitOrderItemId` property.
  - Extended [Order item options](../operations/orderitems.md#order-item-options) with required `IncludedInRatePrice` property.
  - Extended [Tax exemption reason type](../operations/orderitems.md#tax-exemption-reason-type) with French `FR_267_II_2` value.
- [Get all rules](../operations/rules.md#get-all-rules):
  - Extended [Rule action product data](../operations/rules.md#rule-action-product-data) with required `IsIncludedInRatePrice` property.
- [Get all services](../operations/services.md#get-all-services):
- [Get configuration](../operations/configuration.md#get-configuration):
  - Extended [Bookable service data](../operations/services.md#bookable-service-data) with required `DependentRateCalculation` property ([Dependent rate calculation](../operations/configuration.md#dependent-rate-calculation) enum).
- [Get all proformas](../operations/proformas.md#get-all-proformas) (restricted operation):
  - Extended [Proforma](../operations/proformas.md#proforma) response object with required `IsSent` property and optional `DueUtc`, `VariableSymbol` and `PurchaseOrderNumber` properties.
- [Get all payouts](../operations/payouts.md#get-all-payouts) (restricted operation):
  - Extended the request with optional `States` filter parameter.
  - Clarified that a payout in the `Paid` [Payout state](../operations/payouts.md#payout-state) can still change to `Failed`. Documentation-only, no change to API.

{% endupdate %}
{% update date="2026-12-09" %}

## Availability block revenue

- [Get availability block revenue](../operations/availabilityblocks.md#get-availability-block-revenue) (restricted operation):
  - New operation to get the net forecasted, actualised and released revenue of availability blocks (beta).

{% endupdate %}
{% update date="2026-12-09" %}

## Proformas

- [Get all proformas](../operations/proformas.md#get-all-proformas) (restricted operation):
  - New operation to retrieve proformas issued for bills before they are closed.

{% endupdate %}
{% update date="2026-12-02" %}

## Opaque cursor in source assignments

- [Get all source assignments (ver 2024-09-20)](../operations/sourceassignments.md#get-all-source-assignments-ver-2024-09-20) (restricted operation):
  - **Breaking:** `Cursor` in the response changes from a unique identifier to an opaque string. The operation returns the new format from 3 December 2026 in the [demo environment](../guidelines/environments.md#demo-environments) and from 10 December 2026 in the [production environment](../guidelines/environments.md#production-environment). Use the `Cursor` value from the previous response without changes. Do not parse or create it.
  - The operation accepts a `Cursor` in the previous format until 5 January 2027. After that date, a `Cursor` in the previous format returns [400 Bad Request](../guidelines/responses.md#400-bad-request). Start the pagination again without a `Cursor`.
- [Pagination guidelines](../guidelines/pagination.md):
  - Updated the definition of `Cursor`. Its format and the order of items depend on the operation. Documentation-only, no change to API.

{% endupdate %}
{% update date="2026-11-19" %}

## New resource category types

- [Get all resources](../operations/resources.md#get-all-resources):
- [Get all resource categories](../operations/resourcecategories.md#get-all-resource-categories):
- [Add resource categories](../operations/resourcecategories.md#add-resource-categories) (restricted operation):
- [Update resource categories](../operations/resourcecategories.md#update-resource-categories) (restricted operation):
- [Get all restrictions](../operations/restrictions.md#get-all-restrictions):
- [Set restrictions](../operations/restrictions.md#set-restrictions):
- [Clear restrictions](../operations/restrictions.md#clear-restrictions):
  - Extended [Resource category type](../operations/resources.md#resource-category-type) enum with `Boat` and `Treehouse` values.

{% endupdate %}
{% update date="2026-11-13" %}

## Additional expenses in reservation prices

- [Price reservations](../operations/reservations.md#price-reservations):
  - Extended [Reservation price](../operations/reservations.md#reservation-price) response object with `AdditionalExpenses` property, a list of [Reservation price additional expense](../operations/reservations.md#reservation-price-additional-expense) objects.
  - Fixed the response example to show `TotalAmount` and `AdditionalExpenses`. Documentation-only, no change to API.

{% endupdate %}
{% update date="2026-11-10" %}

## Unused permission policy

- Published the [Unused permission policy](../guidelines/unused-permissions.md): Mews removes a permission from an integration when the integration has not used it for 12 months. This applies to all permissions. The API contract does not change.
- A request that needs a removed permission returns [403 Forbidden](../guidelines/responses.md#403-forbidden). The message names the permission.
- To restore a permission, contact [partnersuccess@mews.com](mailto:partnersuccess@mews.com).

{% endupdate %}
{% update date="2026-11-06" %}

## Balance transactions

- [Get all balance transactions](../operations/balancetransactions.md#get-all-balance-transactions) (restricted operation):
  - New operation to retrieve the transactions that make up an enterprise's Mews Payments balance – charges, commissions, fees, payouts and adjustments – whether or not they have been paid out yet (beta).
- [Accounting use case](../use-cases/accounting.md#balance-transactions):
  - Added guidance on balance transactions: the booked and settled date filters, payouts merged into another payout, and how they relate to the payout operations. Documentation-only, no change to API.
- [Get all payouts](../operations/payouts.md#get-all-payouts) (restricted operation):
  - Fixed the sign of `Amount` in the response example and stated it in the [Payout](../operations/payouts.md#payout) description: a payout to the bank account is negative. Documentation-only, no change to API.

{% endupdate %}
{% update date="2026-11-06" %}

## Company purchase order numbers and voucher rate limit

- [Get all companies](../operations/companies.md#get-all-companies):
- [Add company](../operations/companies.md#add-company):
- [Update company](../operations/companies.md#update-company):
  - Extended [Company Options](../operations/companies.md#company-options) response object with `PurchaseOrderNumberRequired` property.
- [Add vouchers](../operations/vouchers.md#add-vouchers):
- [Update vouchers](../operations/vouchers.md#update-vouchers):
  - Raised the maximum number of `AssignedRateIds` from 20 to 25 items in [Voucher Parameters](../operations/vouchers.md#voucher-parameters) and [Assigned rate ids](../operations/vouchers.md#assigned-rate-ids) respectively.

{% endupdate %}
{% update date="2026-10-21" %}

## Customer photos

- [Get all customer photos](../operations/customerphotos.md#get-all-customer-photos):
  - New operation to retrieve the metadata of customers' photos.
- [Set customer photo](../operations/customerphotos.md#set-customer-photo):
  - New operation to set the photo of a customer, as captured during online and kiosk check-in.

{% endupdate %}
{% update date="2026-10-19" %}

## Multi-occupancy availability blocks

- [Availability block allocation](../operations/availabilityblocks.md#availability-block-allocation) (restricted operation):
  - New operation to retrieve the allocation of an availability block per time unit, resource category and occupancy slot (beta).
- [Update service availability](../operations/services.md#update-service-availability):
  - Documented the `PaxCounts` parameter of [Availability update](../operations/services.md#availability-update) in the new [Multi-occupancy availability blocks](../concepts/multi-occupancy-availability-blocks.md) concept page, covering the occupancy split rules, reservation-to-slot matching and cross-slot balancing. Documentation-only, no change to API.
  - Fixed the descriptions of `PaxCounts` and [Pax count](../operations/services.md#pax-count) per OpenAPI Specification. Documentation-only, no change to API.

{% endupdate %}
{% update date="2026-10-16" %}

## Business segment external identifier

- [Get all business segments](../operations/businesssegments.md#get-all-business-segments):
  - Extended the [Business segment](../operations/businesssegments.md#business-segment) response object with optional `ExternalIdentifier` property.

{% endupdate %}
{% update date="2026-10-16" %}

## Italian tax exemption reasons

- [Get all order items](../operations/orderitems.md#get-all-order-items):
- [Get all products](../operations/products.md#get-all-products):
- [Get all rates](../operations/rates.md#get-all-rates):
  - Extended [Tax exemption reason type](../operations/orderitems.md#tax-exemption-reason-type) with the remaining Italian `IT_N3_*`, `IT_N6_*` and `IT_N7` values, and marked the list as not exhaustive.

{% endupdate %}
{% update date="2026-10-02" %}

## Payout operations aligned with balance transactions

- [Get all payouts](../operations/payouts.md#get-all-payouts) (restricted operation):
- [Get all payout transactions](../operations/payouts.md#get-all-payout-transactions) (restricted operation):
  - **Breaking:** Replaced the `Payout provider` and `Payout transaction type` enums with [Payment provider](../operations/payouts.md#payment-provider) and [Balance transaction type](../operations/payouts.md#balance-transaction-type) respectively. Existing values keep their names.
  - Payouts of every payment service provider are now returned, adding `PayPal`, `Braintree`, `WireTransfer` and `MewsFS` to [Payment provider](../operations/payouts.md#payment-provider).
- [Get all payouts](../operations/payouts.md#get-all-payouts) (restricted operation):
  - **Breaking:** Renamed the `PayoutProviders` filter parameter to `PaymentProviders`. A request that still sends `PayoutProviders` is not filtered by provider.
- [Get all payout transactions](../operations/payouts.md#get-all-payout-transactions) (restricted operation):
  - `RollingBalanceAdjustment` transactions are now returned, so a payout's transactions account for its full amount.
  - Changed `CreatedUtc` in the [Payout transaction](../operations/payouts.md#payout-transaction) response object from optional to required.
  - Corrected the `PlatformFee` description in [Balance transaction type](../operations/payouts.md#balance-transaction-type): it is a fee charged by Mews, not by the payment service provider. Documentation-only, no change to API.
- [Accounting use case](../use-cases/accounting.md#payout-reconciliation):
  - Documented which payout transaction types carry a `PaymentId` and how to correlate transactions with payments, and removed the outdated debtor tracking note. Documentation-only, no change to API.

{% endupdate %}
{% update date="2026-10-01" %}

## Higher rate assignment limit for vouchers

- [Add vouchers](../operations/vouchers.md#add-vouchers):
- [Update vouchers](../operations/vouchers.md#update-vouchers):
  - Raised the maximum number of `AssignedRateIds` from 10 to 20 items in [Voucher Parameters](../operations/vouchers.md#voucher-parameters) and [Assigned rate ids](../operations/vouchers.md#assigned-rate-ids) respectively.

{% endupdate %}
{% update date="2026-09-24" %}

## Custom title identifier on customers

- [Add customer](../operations/customers.md#add-customer):
- [Update customer](../operations/customers.md#update-customer):
  - Extended the request with optional `CustomTitleId` parameter, mutually exclusive with `Title`.
- [Get all customers](../operations/customers.md#get-all-customers):
- [Search customers](../operations/customers.md#search-customers):
  - Extended the [Customer](../operations/customers.md#customer) response object with optional `CustomTitleId` property.
- [Update accounts](../operations/accounts.md#update-accounts):
  - Extended [Customer update parameters](../operations/accounts.md#customer-update-parameters) with optional `CustomTitleId` parameter, and the [Customer](../operations/accounts.md#customer) response object with optional `CustomTitleId` property.

{% endupdate %}
{% update date="2026-09-18" %}

## Sell limit state

- [Get sell limit state](../operations/selllimits.md#get-sell-limit-state) (restricted operation):
  - New operation to retrieve the effective sell limits of a daily service per rate, resource category and time unit, together with the numbers already sold and still available (beta).

{% endupdate %}
{% update date="2026-09-18" %}

## Recurring payment identification

- [Get all payments](../operations/payments.md#get-all-payments):
  - Extended the request with optional `Recurring` filter parameter, and [Payment](../operations/payments.md#payment) response object with required `Recurring` property.

{% endupdate %}
{% update date="2026-09-17" %}

## Custom title group and custom title operations

- [Get all custom title groups](../operations/customtitlegroups.md#get-all-custom-title-groups) (restricted operation):
- [Add custom title groups](../operations/customtitlegroups.md#add-custom-title-groups) (restricted operation):
- [Update custom title groups](../operations/customtitlegroups.md#update-custom-title-groups) (restricted operation):
- [Delete custom title groups](../operations/customtitlegroups.md#delete-custom-title-groups) (restricted operation):
  - New operations to retrieve, create, rename and delete the chain's custom title groups (beta).
- [Get all custom titles](../operations/customtitles.md#get-all-custom-titles) (restricted operation):
- [Add custom titles](../operations/customtitles.md#add-custom-titles) (restricted operation):
- [Update custom titles](../operations/customtitles.md#update-custom-titles) (restricted operation):
- [Delete custom titles](../operations/customtitles.md#delete-custom-titles) (restricted operation):
  - New operations to retrieve, create, update and delete the custom titles within a custom title group (beta). A custom title assigned to a customer is returned as `CustomTitleName` in the [Customer](../operations/customers.md#customer) object.

{% endupdate %}
{% update date="2026-09-16" %}

## Bill reissuing

- [Reissue bill](../operations/bills.md#reissue-bill) (restricted operation):
  - New operation to credit a closed bill or issued invoice with a credit note and carry its items over to a new open bill (beta).

{% endupdate %}
{% update date="2026-09-10" %}

## Payout operations

- [Get all payouts](../operations/payouts.md#get-all-payouts) (restricted operation):
  - New operation to retrieve payouts for reconciling bank deposits against Mews (beta). Only payouts executed by a supported payment service provider are returned, currently `Stripe` and `Adyen`.
- [Get all payout transactions](../operations/payouts.md#get-all-payout-transactions) (restricted operation):
  - New operation to retrieve the payment transactions that compose a payout (beta).

{% endupdate %}
{% update date="2026-08-28" %}

## Deletion tracking for loyalty memberships and resources

- [Get all loyalty memberships](../operations/loyaltymemberships.md#get-all-loyalty-memberships):
- [Add loyalty memberships](../operations/loyaltymemberships.md#add-loyalty-memberships):
- [Update loyalty memberships](../operations/loyaltymemberships.md#update-loyalty-memberships):
  - Extended [Loyalty membership](../operations/loyaltymemberships.md#loyalty-membership) response object with required `ActivityState` ([Activity state](../operations/_objects.md#activity-state) enum) and optional `DeletedUtc` properties.
- [Get all resources](../operations/resources.md#get-all-resources):
  - Extended [Resource](../operations/resources.md#resource) response object with optional `DeletedUtc` property.

{% endupdate %}
{% update date="2026-08-28" %}

## Customer association for message threads

- [Add message thread](../operations/messagethreads.md#add-message-thread):
  - Extended the request with optional `CustomerId` parameter to associate the thread with a customer's guest messaging inbox.

{% endupdate %}
{% update date="2026-08-27" %}

## New webhook events for resource deletions and product changes

- [General Webhooks](../events/wh-general.md):
  - Added `ResourceDeleted` event, triggered when a resource is deleted. Enabled per integration partner; contact Mews to opt in.
  - Added `ProductUpdated` and `ProductDeleted` events, triggered when a product is updated or deleted. Requires the product events webhook subscription. Deleting a service does not delete its products, so no `ProductDeleted` events are triggered by service deletion.
  - Like other General Webhook events, the events carry the entity `Id` only – fetch entity details with [Get all resources](../operations/resources.md#get-all-resources) or [Get all products](../operations/products.md#get-all-products).

{% endupdate %}
{% update date="2026-08-21" %}

## New resource category types, customer custom titles

- [Get all resources](../operations/resources.md#get-all-resources):
- [Add resource categories](../operations/resourcecategories.md#add-resource-categories) (restricted operation):
- [Update resource categories](../operations/resourcecategories.md#update-resource-categories) (restricted operation):
- [Get all restrictions](../operations/restrictions.md#get-all-restrictions):
- [Set restrictions](../operations/restrictions.md#set-restrictions):
- [Clear restrictions](../operations/restrictions.md#clear-restrictions):
  - Extended [Resource category type](../operations/resources.md#resource-category-type) enum with `Cabin`, `Pod` and `SunBed` values.
- [Get all customers](../operations/customers.md#get-all-customers):
- [Search customers](../operations/customers.md#search-customers):
- [Add customer](../operations/customers.md#add-customer):
- [Update customer](../operations/customers.md#update-customer):
- [Get all reservations (ver 2017-04-12)](../operations/reservations.md#get-all-reservations-ver-2017-04-12):
- [Get all companionships](../operations/companionships.md#get-all-companionships):
  - Extended [Customer](../operations/customers.md#customer) response object with `CustomTitleName` property – name of the customer's custom title, as configured in the chain's guest titles. Mutually exclusive with `Title`; unlike `Title`, the value is not localized.
  - The property is also included in exports of the `Customer` [Exported entity type](../operations/exports.md#exported-entity-type).
- [Update accounts](../operations/accounts.md#update-accounts):
  - Extended the account's [Customer](../operations/accounts.md#customer) response object with the same `CustomTitleName` property.

{% endupdate %}
{% update date="2026-08-19" %}

## Payment policy operations

- [Get all payment policies](../operations/paymentpolicies.md#get-all-payment-policies) (restricted operation):
- [Get all payment policy assignments](../operations/paymentpolicyassignments.md#get-all-payment-policy-assignments) (restricted operation):
  - New operations to read payment policies and their assignments to rate groups and rates (beta).

{% endupdate %}
{% update date="2026-08-13" %}

## Transaction details for alternative payments

- [Get all payments](../operations/payments.md#get-all-payments):
  - Extended [Alternative payment data](../operations/payments.md#alternative-payment-data) response object with optional `Transaction` property, referencing [Credit card transaction](../operations/payments.md#credit-card-transaction).

{% endupdate %}
{% update date="2026-08-12" %}

## Cancellation policy management operations

- [Get all cancellation policies (ver 2026-07-31)](../operations/cancellationpolicies.md#get-all-cancellation-policies-ver-2026-07-31) (restricted operation):
- [Add cancellation policies](../operations/cancellationpolicies.md#add-cancellation-policies) (restricted operation):
- [Update cancellation policies](../operations/cancellationpolicies.md#update-cancellation-policies) (restricted operation):
- [Delete cancellation policies](../operations/cancellationpolicies.md#delete-cancellation-policies) (restricted operation):
  - New operations to read, create, update and delete cancellation policies (beta).

{% endupdate %}
{% update date="2026-08-12" %}

## Guest portal links, tax codes for dependent rates

- [Generate Guest portal links](../operations/reservations.md#generate-guest-portal-links) (restricted operation):
  - New operation that generates single-use Guest portal links for a reservation and customer.
- [Add rates](../operations/rates.md#add-rates):
- [Set rates](../operations/rates.md#set-rates):
  - Extended [Dependent rate pricing parameters](../operations/rates.md#dependent-rate-pricing-parameters) and [Dependent rate set pricing parameters](../operations/rates.md#dependent-rate-set-pricing-parameters) respectively with optional `TaxCodes` request parameter.

{% endupdate %}
{% update date="2026-08-11" %}

## Billing automation prepayment condition for virtual credit cards

- [Get all billing automations](../operations/billingautomations.md#get-all-billing-automations):
- [Add billing automations](../operations/billingautomations.md#add-billing-automations):
- [Update billing automations](../operations/billingautomations.md#update-billing-automations):
  - Extended [Billing automation prepayment type](../operations/billingautomations.md#billing-automation-prepayment-type) enum with `PrepaidOrVcc` value. A billing automation with this prepayment condition applies to reservations that the OTA flagged as prepaid and to reservations with a virtual credit card attached.
  - Clarified the `All` and `Prepaid` value descriptions to state which reservations each value applies to. Documentation-only, no change to API.

{% endupdate %}
{% update date="2026-07-31" %}

## July 2026 updates

- [Add resource categories](../operations/resourcecategories.md#add-resource-categories) (restricted operation):
- [Update resource categories](../operations/resourcecategories.md#update-resource-categories) (restricted operation):
- [Delete resource categories](../operations/resourcecategories.md#delete-resource-categories) (restricted operation):
  - New operations to create, update and delete resource categories (beta). A resource category cannot be deleted while it still has active resources, overbookings, rate adjustments, channel manager mappings, product rules, promotions, restrictions or active reservations.
- [Get all identity documents](../operations/identitydocuments.md#get-all-identity-documents):
- [Add identity documents](../operations/identitydocuments.md#add-identity-documents):
- [Update identity documents](../operations/identitydocuments.md#update-identity-documents):
  - Extended [Identity document (ver 2024-10-25)](../operations/identitydocuments.md#identity-document-ver-2024-10-25) response object with `IsVerified` property.
  - Extended [Identity document parameters](../operations/identitydocuments.md#identity-document-parameters) and [Identity document update parameters](../operations/identitydocuments.md#identity-document-update-parameters) request objects with `IsVerified` parameter. Defaults to `false` when not specified.
- [Get customers relationships](../operations/customers.md#get-customers-relationships) (restricted operation):
  - Extended request with optional `UpdatedUtc` time interval filter, with a maximum length of 3 months.
  - Extended [Customer relationship](../operations/customers.md#customer-relationship) response object with `UpdatedUtc` property.
- [Get all counters](../operations/counters.md#get-all-counters):
  - Extended [Counter type discriminator](../operations/counters.md#counter-type-discriminator) enum with `PaymentSplitBillCounter` value.
- [Get all order items](../operations/orderitems.md#get-all-order-items):
  - Extended [Tax exemption reason type](../operations/orderitems.md#tax-exemption-reason-type) enum with `IT_N2_1`, `IT_N3_4`, `FR_261_7`, `FR_262_00_BIS`, and `FR_293_B` values.
- [Set rates](../operations/rates.md#set-rates):
  - The `DependentRatePricing` parameter now references [Dependent rate set pricing parameters](../operations/rates.md#dependent-rate-set-pricing-parameters). The object has the same structure as before. Documentation-only, no change to API.

{% endupdate %}
{% update date="2026-07-29" %}

## Deprecation of Add credit card payment operation

- [Add credit card payment](../operations/payments.md#add-credit-card-payment):
  - **Deprecated** operation. Follow the [Payment automation use case](../use-cases/payment-automation.md) to collect and charge payment methods with Mews Payments Checkout.
  - This operation will be discontinued on **10 January 2028**.
  - Existing integrations can keep using this operation until the discontinuation date.

{% endupdate %}
{% update date="2026-07-22" %}

## Payment automation use case documents Mews Payments Checkout

- [Payment automation use case](../use-cases/payment-automation.md):
  - Rewritten to document Mews Payments Checkout, the embeddable checkout for collecting payments and payment methods directly in your application. Covers the payment request and payment method request flows, loading configuration, callback events, styling, and testing. Documentation-only, no change to API.

{% endupdate %}
{% update date="2026-07-03" %}

## Clarified RollingReleaseOffset in availability blocks

- [Get all availability blocks](../operations/availabilityblocks.md#get-all-availability-blocks), [Add availability blocks](../operations/availabilityblocks.md#add-availability-blocks), [Update availability blocks](../operations/availabilityblocks.md#update-availability-blocks):
  - Clarified `RollingReleaseOffset` description and updated examples. Documentation-only, no change to API.

{% endupdate %}
{% update date="2026-06-26" %}

## Add billing automation payment plan generally available

- [Add billing automation payment plan](../operations/paymentplans.md#add-billing-automation-payment-plan):
  - Operation is no longer restricted and is now generally available. It is covered by the standard Connector API [deprecation policy](../deprecations/README.md).
  - Documented that only `Payment card` and `SEPA Direct Debit` payment methods are currently supported. Documentation-only, no change to API.

{% endupdate %}
{% update date="2026-06-24" %}

## Cashier transaction type

- [Get all cashier transactions](../operations/cashiertransactions.md#get-all-cashier-transactions):
  - Extended [Cashier transaction](../operations/cashiertransactions.md#cashier-transaction) response object with optional `Type` property and added the [Cashier transaction type](../operations/cashiertransactions.md#cashier-transaction-type) enum (`CashIn`, `CashOut`, `CashOutTip`, `CashOutExpense`, `CashOutFloatAdjustment`). The property is not set for legacy transactions created before the type was tracked.

{% endupdate %}
{% update date="2026-06-19" %}

## Allowances use case documentation

- [Allowances use cases](../use-cases/allowances.md):
  - New use case documentation, no change to API.
  - Documents allowance-related order item types (`AllowanceDiscount`, `AllowanceBreakage`, `AllowanceContraBreakage`) and how charges posted against a guest with an active allowance are automatically offset by an `AllowanceDiscount` order item.

{% endupdate %}
{% update date="2026-06-11" %}

## Removed reservation-based Add payment plan from the documentation

- Add payment plan:
  - **Removed** restricted operation from the documentation. It is superseded by [Add billing automation payment plan](../operations/paymentplans.md#add-billing-automation-payment-plan).

{% endupdate %}
{% update date="2026-06-11" %}

## May 2026 updates

- [Add availability blocks](../operations/availabilityblocks.md#add-availability-blocks):
  - Extended [Availability block parameters](../operations/availabilityblocks.md#availability-block-parameters) request object with `TemplateRateId` parameter, replacing `RateId`. The block is always created with a new dedicated rate based on this template, so the `RateId` returned in the response differs from the `TemplateRateId` provided in the request. This is not a new behavior, but the new property makes it explicit.
  - **Deprecated:** `RateId` parameter in [Availability block parameters](../operations/availabilityblocks.md#availability-block-parameters). Use `TemplateRateId` instead. `RateId` is kept as a synonym for backward compatibility and is ignored when `TemplateRateId` is provided.
- [Get all products](../operations/products.md#get-all-products):
  - Extended [Product](../operations/products.md#product) response object with `ExcludePriceFromOffer` property.
- [Get bill PDF](../operations/bills.md#get-bill-pdf):
  - Documented the "Property Financial Document Print Event Weekly Count" quota. Documentation-only, no change to API.
- [Get service availability (ver 2024-01-22)](../operations/services.md#get-service-availability-ver-2024-01-22):
  - Operation is no longer restricted and is now generally available.

{% endupdate %}
{% update date="2026-05-21" %}

## Removed CheckOverbooking and CheckRateApplicability from Update reservations

- [Update reservations](../operations/reservations.md#update-reservations):
  - Removed `CheckOverbooking` and `CheckRateApplicability` request parameters. These were never implemented in this operation and had no effect. Documentation-only, no change to API.

{% endupdate %}
{% update date="2026-05-11" %}

## April 2026 updates

- [Get customers relationships](../operations/customers.md#get-customers-relationships) (restricted operation):
  - New operation to retrieve relationships between customers (beta).
- [Add billing automation payment plan](../operations/paymentplans.md#add-billing-automation-payment-plan) (restricted operation):
  - New operation to add a payment plan connected to a billing automation (beta).
- [Get configuration](../operations/configuration.md#get-configuration):
  - Extended [Enterprise](../operations/configuration.md#enterprise) response object with `ShortName` property.
  - Extended [Accounting configuration option](../operations/configuration.md#accounting-configuration-option) enum with `EmailClosedBillsAfterCheckout` value.
- [Get all enterprises](../operations/enterprises.md#get-all-enterprises):
  - Extended [Enterprise](../operations/enterprises.md#enterprise) response object with `ShortName` property.
- [Price reservations](../operations/reservations.md#price-reservations):
  - Extended [Reservation parameters](../operations/reservations.md#reservation-parameters) request object with `AssignedResourceId` and `AssignedResourceLocked` properties.

{% endupdate %}
{% update date="2026-04-30" %}

## Integration Webhooks documentation update

- [Integration Webhooks](../events/wh-integration.md#integration-webhooks):
  - Clarified contract and description of `Requestor` field in integration created data. Documentation-only, no change to API.

{% endupdate %}
{% update date="2026-04-23" %}

## Blocklist replaces Blacklist in customer classifications

- [Update accounts](../operations/accounts.md#update-accounts):
  - Extended [Customer update classifications](../operations/accounts.md#customer-update-classifications) request object with `Blocklist` property.
  - Extended [Customer classifications](../operations/accounts.md#customer-classifications) response object with `Blocklist` property.
  - **Deprecated:** `Blacklist` property in [Customer update classifications](../operations/accounts.md#customer-update-classifications) and [Customer classifications](../operations/accounts.md#customer-classifications). Use `Blocklist` instead.
- [Get all customers](../operations/customers.md#get-all-customers):
- [Add customer](../operations/customers.md#add-customer):
- [Update customer](../operations/customers.md#update-customer):
- [Search customers](../operations/customers.md#search-customers):
  - Extended [Customer classification](../operations/customers.md#customer-classification) enum with `Blocklist` value.
  - Removed incorrect `None` value from [Customer classification](../operations/customers.md#customer-classification) enum.
  - **Deprecated:** `Blacklist` value in [Customer classification](../operations/customers.md#customer-classification) enum. Use `Blocklist` instead.

{% endupdate %}
{% update date="2026-04-16" %}

## New export entity type: Ledger entries

- [Add export](../operations/exports.md#add-export):
- [Get all exports](../operations/exports.md#get-all-exports):
  - Extended [Exported entity type](../operations/exports.md#exported-entity-type) enum with `LedgerEntry` value (beta).
  - Extended [Export data filters](../operations/exports.md#export-data-filters) with `LedgerEntryFilters` parameter required `LedgerEntry` type.
  - Added [Export ledger entry data filters](../operations/exports.md#export-ledger-entry-data-filters) object with `Posting` date interval filter.
  - Added [Ledger entry](../operations/_export-types.md#ledger-entry) entity definition for exported ledger entry file content (beta).

{% endupdate %}
{% update date="2026-04-08" %}

## Payments and payment methods updates

- [Get all payments](../operations/payments.md#get-all-payments):
  - Extended [Payment data](../operations/payments.md#payment-data) response object with `Alternative` property.
  - Extended [Payment data discriminator](../operations/payments.md#payment-data-discriminator) with `Alternative` value.
  - Added [Alternative payment data](../operations/payments.md#alternative-payment-data) response object with [Alternative payment method type](../operations/payments.md#alternative-payment-method-type) enum.
  - **Deprecated:** `DepositCreditCard` value in [External payment type](../operations/payments.md#external-payment-type). Only supported for existing partners.
- [Add payment requests](../operations/paymentrequests.md#add-payment-requests):
  - Extended [Payment request parameters](../operations/paymentrequests.md#payment-request-parameters) request object with optional `BillId` parameter.

{% endupdate %}
{% update date="2026-03-25" %}

## March 2026 updates

- [Get all billing automations](../operations/billingautomations.md#get-all-billing-automations):
- [Add billing automations](../operations/billingautomations.md#add-billing-automations):
- [Update billing automations](../operations/billingautomations.md#update-billing-automations):
- [Update billing automations assignments](../operations/billingautomations.md#update-billing-automations-assignments):
  - Extended [Billing automation](../operations/billingautomations.md#billing-automation) response object with `UpdatedUtc`, `CreatorProfileId`, and `UpdaterProfileId` properties.
- [Get all customers](../operations/customers.md#get-all-customers):
- [Search customers](../operations/customers.md#search-customers):
- [Add customer](../operations/customers.md#add-customer):
- [Update customer](../operations/customers.md#update-customer):
  - Extended [Customer](../operations/customers.md#customer) response object with `BirthCountryCode`, `BirthCountrySubdivisionCode`, and `ItalianLotteryCode` properties.
  - Extended request objects with `BirthCountryCode`, `BirthCountrySubdivisionCode`, and `ItalianLotteryCode` parameters.
- [Update accounts](../operations/accounts.md#update-accounts):
  - Extended [Company update parameters](../operations/accounts.md#company-update-parameters) request object with `ItLotteryCode` parameter.
  - Extended [Company](../operations/accounts.md#company) response object with `ItLotteryCode` property.
- [Get all payments](../operations/payments.md#get-all-payments):
  - Extended [Payment](../operations/payments.md#payment) response object with `PaymentRequestId` property.

{% endupdate %}
{% update date="2026-02-27" %}

## New operation: Close tasks

- [Close tasks](../operations/tasks.md#close-task):
  - New operation to close tasks.

{% endupdate %}
{% update date="2026-02-25" %}

## 25th February 2026

- [Get service availability (ver 2024-01-22)](../operations/services.md#get-service-availability-ver-2024-01-22):
  - Extended [Service availability metrics](../operations/services.md#service-availability-metrics) with `HouseUse`.
- [Add payment method request](../operations/paymentmethodrequests.md#add-payment-method-request):
  - New operation. Adds a payment method request to a customer or company account, prompting them to provide a payment method such as a payment card or SEPA direct debit.

{% endupdate %}
{% update date="2026-02-10" %}

## Restrictions removal

- Add restrictions:
- Delete restrictions:
  - **Removed** operations. See [Migration guide: Restrictions (add/delete to set/clear)](../deprecations/migration-guide-restrictions-set-clear.md) for details.

{% endupdate %}
{% update date="2026-01-20" %}

## January 2026 updates

- [Add payment requests](../operations/paymentrequests.md#add-payment-requests):
  - Extended request object with `SendPaymentRequestEmails` parameter.
- [Get all reservations (ver 2023-06-06)](../operations/reservations.md#get-all-reservations-ver-2023-06-06):
  - Extended [Commander origin](../operations/reservations.md#commander-origin) with `RoomingList`.
- [Get all taxations](../operations/taxations.md#get-all-taxations):
- [Get all tax environments](../operations/taxenvironments.md#get-all-tax-environments):
  - Updated examples. Documentation-only, no change to API.

{% endupdate %}
{% endupdates %}
