It's convenient to create a new project for each store that you want to migrate to Shopify.
To create it, use the `new` sub-command:

```
$ shopify_transporter new example-magento-conversion --platform=magento
     create  example_magento_migration/Gemfile
     create  example_magento_migration/config.yml
     create  example_magento_migration/lib/magento/custom_pipeline_stages
```

The `new` sub-command creates a project folder with the following:

* a `Gemfile` that references the `shopify_transporter` gem. This allows custom pipeline stages
to refer to the base classes that are defined in the `shopify_transporter` gem.

* a configuration file (`config.yml`) that provides the configuration required for each pipeline stage
in the conversion process.

* a folder to hold additional custom pipeline stages you may define later

Switch to the project directory. For example:

```
cd example_magento_migration
```

As with any Ruby project, you need to run the following command before you create and run any custom pipeline stages:

```
$ bundle install
```
