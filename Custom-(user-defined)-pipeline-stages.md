`shopify_transporter` `convert` processes its input files, each of which contains an array of JSON objects extracted from the third-party platform, through a series of pipeline stages. These stages, and the order in which they are to be processed, are defined in the `config.yml` file. 

Any custom conversion logic can be written in additional custom pipeline stages.

### Create custom pipeline stages
To define your own custom pipeline stage, run the following command:
```
$ shopify_transporter generate YourCustomStageName --object customer
      create  lib/custom_pipeline_stages/your_custom_stage_name.rb
Updated config.yml with the new pipeline stage
```
The above command will generate a new file named `your_custom_stage_name.rb` that contains a stubbed out version of the class, for which the body of the `convert` method will need to be provided by the user.

The `convert` method receives a `Hash` representing the JSON object currently being processed, as well as the current state of the corresponding Shopify object being converted (as determined by looking at the `record_key` defined in `config.yml`). The method's responsibility is to inject into the Shopify object the relevant attributes from the input object.  

The newly-created pipeline stage is automatically added to `config.yml` by the `generate` sub-command.

### Use custom pipeline stages
Add all your customized conversion logic in the file created in the last step. When you run the `convert` sub-command, the input will be passed through each pipeline stage, including any custom pipeline stages listed in `config.yml`.

Here's what your custom pipeline stage will look like when it's generated:

```
module CustomPipeline
  module Customer
    class YourCustomStageName < ShopifyTransporter::Pipeline::Stage
      def convert(input, record)
      #  The convert command reads the input files one-by-one, line-by-line.
      #
      #  For each row, the value of the record_key column is used to lookup the Shopify object being built.
      #
      #  If the Shopify object doesn't exist, it's created as a default empty hash.
      #
      #  It's the role of a pipeline stage to examine the input rows and populate attributes on the Shopify object.
      #
      #  For example, the TopLevelAttributes stage of a Magento customer migration would look for a column called firstname on the input,
      #  and then populate the Shopify object accordingly:
      #
      #  record['first_name'] = input['firstname']
      #
      #  Any modifications to the record within a pipeline stage are permanent to the Shopify record associated with the record_key.
      #
      #  The next pipeline stage to receive the record will receive the same input and the existing record which would consist of:
      #
      #  {
      #     'first_name' => 'John',
      #  }
      end
    end
  end
end
```

You should 