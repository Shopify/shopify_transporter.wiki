# Shopify Transporter

`shopify_transporter` is a command-line tool that offers capabilities to extract and convert data from third-party platforms into a Shopify-friendly format.

This format can then be imported into Shopify via the [Transporter app](https://help.shopify.com/manual/migrating-to-shopify/transporter-app).

`shopify_transporter` offers built-in support for migrations from Magento (version 1), as well as providing support for you to write your own transformations for other platforms.

*Note: the Transporter app is available to Shopify Plus plans only.*

## Basic usage

Here's how you can get started migrating a store from a third-party platform onto Shopify using the Transporter suite of tools.

  1. Follow the [[Getting started|Getting started]] guide to install the necessary requirements.
  2. [[Create a new project|Creating a new project]] for the source store.
  3. Something something set up your configuration file something something.
  4. [[Export data|Export]] from your source store.
  5. [[Convert the exported data|Convert]] into a Shopify-formatted CSV file.
  6. Use the [Transporter app](https://help.shopify.com/manual/migrating-to-shopify/transporter-app) to import the Shopify-formatted CSV file into a Shopify store

## Submitting Issues

Please open an issue here if you encounter a specific bug with this library or if something is documented
incorrectly.

Before filing an issue, please ensure that:

- The issue is not already covered in another open issue
- The issue does not contain any confidential or personally identifiable information
- The issue is specifically regarding the `shopify_transporter` gem and not related to the Transporter App.

## Contributing

When contributing to this repository, please first discuss the change you wish to make via issue,
email, or any other method with the owners of this repository before making a change. 

### Pull Request Process

1. Ensure that all code you are adding is described by unit tests.
2. Ensure the code in the pull request passes linting, and that all the unit tests pass.
3. Request reviews from at least two of the [owners of the repository](https://github.com/Shopify/shopify_transporter/graphs/contributors).

### Running unit tests

Our test suite is written using [RSpec](http://rspec.info/). To run all the tests:

```
bundle exec rspec
```

### Running the linter

We use [Rubocop](https://github.com/rubocop-hq/rubocop) to keep our code clean and consistent. It's important that our entire codebase satisfies our linting rules. To run the linter manually:

```
bundle exec rake rubocop
```

To automatically resolve any basic linting issues, you can run:

```
bundle exec rake rubocop:autocorrect
```

### Building and installing locally

To build locally run the following command:

```
$ bundle exec rake build

shopify_transporter 1.0.0 built to pkg/shopify_transporter-1.0.0.gem.
```

Then, you can install the gem system-wide by running:

```
$ gem install pkg/shopify_transporter-1.0.0.gem

Successfully installed shopify_transporter-1.0.0
Parsing documentation for shopify_transporter-1.0.0
Installing ri documentation for shopify_transporter-1.0.0
Done installing documentation for shopify_transporter after 0 seconds
1 gem installed
```
Your locally built gem is now installed system-wide.

