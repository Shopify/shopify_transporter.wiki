Run `shopify_transporter export` in order to export data from your third-party platform. The following command executes the built-in Magento customer exporter:

```
shopify_transporter export --object=customer > magento_customers.json
```

In this example, the exported customer objects are saved to *magento_customers.json*.

In order to export data, API credentials must be provided in `config.yml`. For example, to use the built-in Magento exporters, you must enter the following fields:

```
export_configuration:
  soap:
    hostname: your-magento-host.com
    username: your-soap-username
    api_key: your-soap-api-key
```

#### Exporting products from Magento 1.x

To export full product data from Magento 1.x, Shopify Transporter requires a connection to the Magento database in addition to the SOAP API credentials. Here’s an example `config.yml` snippet for exporting products:
```
export_configuration:
  soap:
    hostname: your-magento-host.com
    username: your-soap-username
    api_key: your-soap-api-key
  database:
    host: 123.456.88.99
    port: 3306
    user: root
    password: ''
    database: magento_database_name
```

The `export` command will open connections to the Magento database as well as the Magento SOAP API.

During the export process, data will be cached in a generated `cache/` directory. If the exported data seems out of date, you may need to wipe this folder.

Currently, we support the exporting of Customers, Orders, and Products.

