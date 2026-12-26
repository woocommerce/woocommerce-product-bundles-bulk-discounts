# Product Bundles - Bulk Discounts

### What's This?

Mini-extension for [WooCommerce Product Bundles](https://woocommerce.com/products/product-bundles/) that allows you to create dynamic pricing rules and offer bulk quantity discounts.

### How It Works

To add bulk discounts to a Product Bundle, navigate to **Product Data > Bundled Products** and locate the **Bulk discounts** field. Add one discount rule per line using:

* quantity range format - e.g. **1 - 5 | 5**
* single quantity format - e.g. **6 | 10**
* "equal to or higher" format - e.g. **7+ | 15**

<img width="804" alt="Adding bulk discount rules." src="https://user-images.githubusercontent.com/1783726/32772873-fecc3c3e-c92f-11e7-96a5-a3626589ea12.png">

When a Product Bundle with bulk discounts is configured, the price total that's normally displayed above the add-to-cart button changes slightly to include some extra information:

* The current **Subtotal** (price before discount).
* The applicable **Discount** amount.
* The final **Total** (price after discount).

<img width="1168" alt="Purchasing a Bundle with bulk discounts." src="https://user-images.githubusercontent.com/1783726/32772911-1d0c0bc0-c930-11e7-9bac-8727a7def01f.png">

### Note

By default, bulk discounts are applied to the prices of all bundled products that are **Priced Individually**.

If a Product Bundle with bulk discount rules has a static/base **Regular Price** and/or **Sale Price**, its static/base price component will remain unchanged.

To discount static/base bundle prices, use the following snippet:

`add_filter( 'wc_pb_bulk_discount_apply_to_base_price', '__return_true' );`

### Important

Requires WooCommerce Product Bundles 8.0+.

### ZIP files for automated tests

The tests of Product Bundles can install the real add-on from the releases of this repository, so they do not depend on WordPress.org. The files are for testing only and contain exactly what merchants received. No sign-in is needed to download them. Version 1.2.0 was available on GitHub only, so its ZIP is built from the tag.

| Version | ZIP | SHA-256 |
| --- | --- | --- |
| 2.0.3 | [product-bundles-bulk-discounts-for-woocommerce.2.0.3.zip](https://github.com/woocommerce/woocommerce-product-bundles-bulk-discounts/releases/download/2.0.3/product-bundles-bulk-discounts-for-woocommerce.2.0.3.zip) | `5795a7e9636aa9486fd0354bde4eea2923bf33c4aae1ec6ca39947fb50a472dc` |
| 1.4.1 | [product-bundles-bulk-discounts-for-woocommerce.1.4.1.zip](https://github.com/woocommerce/woocommerce-product-bundles-bulk-discounts/releases/download/1.4.1/product-bundles-bulk-discounts-for-woocommerce.1.4.1.zip) | `f7b17ee7c454c4553788ce44b73e3f2945733400c1ae9a2e57a2d146d6525602` |
| 1.3.0 | [product-bundles-bulk-discounts-for-woocommerce.1.3.0.zip](https://github.com/woocommerce/woocommerce-product-bundles-bulk-discounts/releases/download/1.3.0/product-bundles-bulk-discounts-for-woocommerce.1.3.0.zip) | `0420165f1c8ca344507c03192fe9224638215b90a136508b08a3057b2910356e` |
| 1.2.0 | [woocommerce-product-bundles-bulk-discounts.1.2.0.zip](https://github.com/woocommerce/woocommerce-product-bundles-bulk-discounts/releases/download/1.2.0/woocommerce-product-bundles-bulk-discounts.1.2.0.zip) | `6211278cc48b6acaf989617f518a10c6fd7ba80ba399aff827f917a3d974b207` |

In a test job, download the file with `curl -fsSL -O <link>` and compare its checksum before you install it.
