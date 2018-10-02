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
Please add all your customized conversion logic in the file created in the last step. By running the `convert` sub-command, the input will go through the chain of pipeline stages defined, including the customize stages users just added. 