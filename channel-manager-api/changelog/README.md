# Changelog

{% updates format="full" %}
{% update date="2026-11-27" %}

## Required program code in loyalty info

- [Mews: Process group](../mews-operations/reservations.md#process-group) and [Mews: Process availability block](../mews-operations/availabilityBlock.md#process-availability-block):
  - Corrected `programCode` in the [Loyalty Info](../mews-operations/reservations.md#loyalty-info) object to be required. Mews ignores the whole `loyaltyInfo` object without it. Documentation-only, no change to API.

{% endupdate %}
{% update date="2026-11-26" %}

## Required properties in Process group

- [Mews: Process group](../mews-operations/reservations.md#process-group):
  - Corrected `customer` and `currencyCode` to be optional only when the whole group is canceled with an empty `reservations` collection. Documentation-only, no change to API.
- [Mews: Process group](../mews-operations/reservations.md#process-group) and [CHM: Process group](../channel-manager-operations/reservations.md#process-group):
  - Corrected `spaceTypeCode`, `ratePlanCode`, `from` and `to` in the [Reservation](../mews-operations/reservations.md#reservation) object to be required for canceled reservations too. Documentation-only, no change to API.

{% endupdate %}
{% update date="2026-11-18" %}

## Availability and restriction properties

- [CHM: Update availability](../channel-manager-operations/inventory.md#update-availability):
  - Documented the informational `availabilityAdjustment`, `resources`, `outOfOrderResources` and `overbookedReservations` properties of the [Availability](../channel-manager-operations/inventory.md#availability) object. Documentation-only, no change to API.
- [CHM: Update restrictions](../channel-manager-operations/inventory.md#update-restrictions):
  - Documented the optional `states` property of the [Restriction](../channel-manager-operations/inventory.md#restriction) object. Documentation-only, no change to API.

{% endupdate %}
{% endupdates %}
