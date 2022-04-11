This extension works by bypassing the default [behavior of taxes in Solidus](https://guides.solidus.io/developers/calculators/tax-calculator.html#tax-calculator). Instead of using tax rates to calculate an isolated tax amount per item, tax calculations have to be aware of all items in the order to account for complicated tax laws in the US.

## A Brief Overview of Tax Calculation in Solidus

When an order is updated through the `Spree::OrderUpdater`, taxes are updated with the configurable [`tax_adjuster_class`](https://github.com/solidusio/solidus/blob/2762219f7e3fb8a2e1e50ca021945b8c30f796b5/core/app/models/spree/order_updater.rb#L219).

The default `tax_adjuster_class` will use the configurable [`tax_calculator_class`](https://github.com/solidusio/solidus/blob/2762219f7e3fb8a2e1e50ca021945b8c30f796b5/core/app/models/spree/tax/order_adjuster.rb#L17) to calculate the taxes.

The [Solidus default tax calculator](https://github.com/solidusio/solidus/blob/2762219f7e3fb8a2e1e50ca021945b8c30f796b5/core/app/models/spree/tax_calculator/default.rb) will use the configured `Spree::TaxRate`s to calculate taxes on a per item basis.

## How Solidus TaxJar modifies Tax Calculator 

This extension configures the `tax_calculator_class` with a custom calculator. This calculator **completely ignores** `Spree::TaxRate`s for the purposes of it's calculations and uses the tax amounts returned from the TaxJar API instead.

## Using this extension alongside other tax calculation strategies

If you for example wanted to use `Spree::TaxRate`s for orders in Europe, but TaxJar for orders in the U.S., you could create your own `tax_calculator_class`. Within this class, you could either direct tax calculation to the `SuperGood::SolidusTaxjar::TaxCalculator`, or to a calculator that uses `Spree::TaxRate`s (or any other strategy).