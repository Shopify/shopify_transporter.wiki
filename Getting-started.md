### Prerequisites
- Ruby (version 2.4.0 or higher).
- Ability to install Ruby gems. 

### Environments
- We test and support the gem for MacOS environments. 
- While not officially supported, the gem may work on other operating systems provided they meet the above requirements.

### Installing 
`shopify_transporter` is published using [RubyGems](https://libraries.io/rubygems/shopify_transporter). Run the following command to install the `shopify_transporter` gem:

```
$ gem install shopify_transporter
```

After you install the gem, you should find the executable `shopify_transporter` available in your path:

```
$ which shopify_transporter
/usr/local/bin/shopify_transporter
```

### Troubleshooting

#### Failures regarding Ruby version?

Check if the system has correct Ruby version by typing the following in your terminal:

```
$ ruby -v
```

If the system is using any version lower than 2.4.0, please use your ruby version manager of choice (`rvm`, `rbenv`, `chruby`) to ensure your Ruby version is greater than 2.4.0 when using the gem.

#### Failures regarding gem installation?

Please visit [the Bundler website](https://bundler.io/) to troubleshoot issues with installing gems.


