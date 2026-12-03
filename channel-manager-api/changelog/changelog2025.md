# Changelog 2025

## 25th July 2025

* [CHM: Process group](../channel-manager-operations/reservations.md#process-group):
  * Extended request object with new `booker` property.

## 29th May 2025

* Further refinements to the partner journey, including [Your integration journey](../your-journey/README.md) and [Environments](../guidelines/environments.md). Documentation-only, no change to API.

## 16th April 2025

* Minor refinements to [Your integration journey](../your-journey/README.md) and [Certification](../your-journey/certification.md) pages. Documentation-only, no changes to API.

## 15th April 2025

* [Mews: Process availability block](../mews-operations/availabilityBlock.md#process-availability-block):
  * Extended [Rate](../mews-operations/availabilityBlock.md#rate) object with `occupancyAdjustments` property to specify extra occupancy adjustments for various age categories.
* Improvements to [Your integration journey](../your-journey/README.md) and [Certification](../your-journey/certification.md) pages. Documentation-only, no changes to API.

## 17th March 2025

* [Mews: Process group](../mews-operations/reservations.md#process-group):
  * Extended request object with new `booker` property.

## 12th March 2025

* [Mews: Process availability block](../mews-operations/availabilityBlock.md#process-availability-block):
  * Extended request object with `paymentCard` property.
  * Extended [Rate](../mews-operations/availabilityBlock.md#rate) object with `prices` property to specify occupancy-based prices.
  * **Deprecated** `grossAmount` property in the [Rate](../mews-operations/availabilityBlock.md#rate) object. Use `prices` instead.
  * **Breaking!** Endpoint URL changed to be sent via PCI proxy. **You must update the URL used for this operation**.
