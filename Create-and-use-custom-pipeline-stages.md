The `shopify_transporter` processes the input, which is a list of third-party platform objects, through a series of pipeline stages. These stages, and the order in which they are to be processed, are defined in the `config.yml` file. 

To add any customized conversion logic per users desire, see the following instructions about creating and using custom pipeline stages.

### Create custom pipeline stages
To define your own customized pipeline stage, run the following command:
```
$ shopify_transporter generate YourCustomStageName --object customer
      create  lib/custom_pipeline_stages/your_custom_stage_name.rb
Updated config.yml with the new pipeline stage
```
The above command will generate a new file named `your_custom_stage_name.rb` belonging to module `customer`. The pipeline stage's convert method receives the row currently being processed, as well as the current state of the corresponding Shopify object being converted. The method's responsibility is to inject into the Shopify object the relevant attributes from the input row.  
### Use custom pipeline stages
The newly-created pipeline stage is added to `config.yml` automatically by the `generate` sub-command. Please add all your customized conversion logic in the file created in the last step. By running the `convert` sub-command, the input will go through the chain of pipeline stages defined, including the customize stages users just added. 