# Shopify Transporter

`shopify_transporter` is a command-line tool that offers capabilities to extract and convert data from third-party platforms into a Shopify-friendly format.

This format can then be imported into Shopify via the [Transporter app](https://help.shopify.com/manual/migrating-to-shopify/transporter-app).

`shopify_transporter` offers built-in support for migrations from Magento (version 1), as well as providing support for you to write your own transformations for other platforms.

*Note: the Transporter app is available to Shopify Plus plans only.*

## Submitting Issues

Please open an issue here if you encounter a specific bug with this library or if something is documented
incorrectly.

When filing an issue, please ensure that:

- The issue is not already covered in another open issue
- The issue does not contain any confidential or personally identifiable information
- The issue is specifically regarding the `shopify_transporter` gem and not related to the Transporter App.

## Basic usage

*THESE SHOULD BE HYPERLINKS TO THE APPROPRIATE WIKI SUB-PAGES*

[[Test Installation Hyperlink|Installation]]

A typical approach for migrating a store from a third-party platform onto Shopify using the Transporter suite of tools might be:

  1. Create a new project for that store
  2. Set up the `config.yml` file
  3. Use the `export` command to download data from the source store
  4. Use the `convert` command to transform the exported data into a Shopify-formatted CSV file
  5. Use the [Transporter app](https://help.shopify.com/manual/migrating-to-shopify/transporter-app) to import the Shopify-formatted CSV into a Shopify store

  1. [[Install `shopify_transporter`|Installation]].
  2. [[Create a new project|New]] for the source store.
  3. Something something set up your configuration file something something.
  4. [[Export data|Export]] from your source store.
  5. [[Convert the exported data into a Shopify-formatted CSV file|Convert]].
  6. Use the [Transporter app](https://help.shopify.com/manual/migrating-to-shopify/transporter-app) to import the Shopify-formatted CSV file into a Shopify store
