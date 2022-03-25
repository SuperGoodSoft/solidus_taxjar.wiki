This extension works by bypassing the default [behavior of taxes in Solidus](https://guides.solidus.io/developers/calculators/tax-calculator.html#tax-calculator). Instead of using tax rates to calculate tax on a per item basis, tax is calculated on an order level basis to account for complicated tax laws.

This extension configures the `Spree::Config.tax_calculator_class` with its own custom calculator that calls out to the TaxJar API to determine the taxes for the whole order. Tax rates configured are ignores for this purpose as the rates known by TaxJar are used.

