This extension works by bypassing the default [behavior of taxes in Solidus](https://guides.solidus.io/developers/calculators/tax-calculator.html#tax-calculator). Instead of using tax rates to calculate an isolated tax amount per item, tax calculations have to be aware of all items in the order to account for complicated tax laws in the US.

## A Brief Overview of Tax Calculation in Solidus

When an order is updated through the `

This extension configures the `Spree::Config.tax_calculator_class` with its own custom calculator that calls out to the TaxJar API to determine the taxes for the whole order. Tax rates configured are ignores for this purpose as the rates known by TaxJar are used.


