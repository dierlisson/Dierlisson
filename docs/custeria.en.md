# Custeria — from MVP definition to Google Play

[Português](./custeria.md) · [GitHub profile](../README.en.md)

**Native Android · Kotlin, Jetpack Compose, Room, and StateFlow · Published proprietary product**

I conceived, built, tested, and published Custeria as its sole developer. I continue to maintain and improve the app. Its source code is kept in a private repository to protect intellectual property and internal product information.

[Google Play](https://play.google.com/store/apps/details?id=com.dsjdev.custeria) · [Official website](https://custeria.dsjdev.com.br/)

## The problem and the MVP

Confectioners, artisan food makers, and small food businesses need to turn package prices, recipe quantities, and other production costs into a selling price. For example, 250 g from a 1 kg package bought for R$12 costs R$3 to use in a recipe. Pricing may also need to account for yield, labor, and overhead.

The MVP focused on recording ingredients, calculating recipe costs, and simulating a selling price. To reduce initial setup, I evaluated ways to estimate cooking gas costs. Preparation time alone did not capture equipment consumption or shared oven use. This led to a configurable estimate in Simple mode and more detailed cost controls in Complete mode.

## Available features

- Ingredient management with fractional quantities and unit conversion.
- Recipes, recipe costing sheets, and production cost calculations based on recorded ingredients.
- Selling price simulation per item or kilogram in Simple and Complete modes, with options for labor and overhead.
- Order management and tracking of received and outstanding payments.
- A dashboard for revenue, costs, and profit based on records in the app.
- PDF quotes and menus, as well as data backups.

## Engineering decisions

| Problem | Technical decision | Implementation | Outcome | Lesson |
| --- | --- | --- | --- | --- |
| Purchase prices and amounts used may be recorded in different units. | Convert compatible units before calculating proportional cost. | I kept conversions in the domain layer and tested fractional quantities and combinations of units. | Recipe costs reflect the portion of each ingredient used. | Purchase, usage, and selling units need to be explicit. |
| The recipe list and price simulator need to respond to the same change in ingredient prices. | Use the same calculation rules in both workflows. | I separated calculations from the UI and added tests for consistency across screens and recalculation after ingredient price changes. | Updated costs are reflected in both pricing workflows. | Test the same business rule across every workflow that displays its result. |
| Ingredients, recipes, and orders need to remain accessible with unreliable connectivity. | Persist data from core workflows on the device. | I separated the app into domain, data, and presentation layers. I used Room for persistence and Kotlin Coroutines and StateFlow for asynchronous work and Compose UI state. | Core lookup and calculation workflows can use local data. | Planning persistence early helps keep the app useful in real working environments. |

## Testing, release, and privacy

I organized closed testing in Google Play Console. Finding testers who would stay engaged was one of the biggest challenges. I invited friends and family and recruited external participants through the iTester community. Testers used the app on different devices and gave feedback on account creation and the interface. I repeated testing after making fixes and before release. The automated suite covers pricing rules, unit conversion, orders, and backup validation, among other scenarios.

While preparing the production release, I reviewed distribution settings and validated imported data in the backup restore workflow. The app’s data safety disclosure and privacy policy are available from its Google Play listing.

## Maintenance and next steps

I continue to fix issues, review security decisions, and improve the architecture, pricing rules, and user experience. User feedback helps me prioritize improvements.
