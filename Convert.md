Run `shopify_transporter` and use the `convert` command to convert your objects from the
third-party platform to the Shopify format. For example, the following command converts a
JSON file that contains customers (*magento_customers.json*) from Magento to Shopify:

```
shopify_transporter convert --config=config.yml --object=customer magento_customers.json > shopify_customers.csv
```

In this example, the converted customer objects are saved to *shopify_customers.csv*. If errors occur during the conversion, they will appear in your terminal.

#### Convert multiple files

To convert multiple files to Shopify’s format, separate the file names with a space:

```
shopify_transporter convert --config=config.yml --object=customer magento_customers_1.json magento_customers_2.json ...
```
