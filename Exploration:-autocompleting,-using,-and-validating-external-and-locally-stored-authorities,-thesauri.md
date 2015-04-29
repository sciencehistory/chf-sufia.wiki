## Sufia Implementation (current functionality)
Example: the location field uses autocomplete by default. However, the field is not invalid when you enter a missing value.

### Autocomplete logic
https://github.com/projecthydra/sufia/blob/master/app/assets/javascripts/sufia/edit_metadata.js
* uses [jqueryui autocomplete](http://api.jqueryui.com/autocomplete)
* notable lines: 
 * 6:  source is a locally-hosted json endpoint authorities/generic_files/
  * [controller for that endpoint](https://github.com/projecthydra/sufia/blob/7eaeef5e197b14b401e01fc52d55b1125a787f94/app/controllers/authorities_controller.rb) is straightforward 
 * 21: a note that geonames is externally hosted. Is that why it works out of the box? There must be another way of populating authority data.
 * 52: subject, language are configured to autocomplete. This doesn't happen out-of-the-box so what needs to be done?
  * Looks like a rake task called harvest -- not included with sufia? https://github.com/psu-stewardship/scholarsphere/blob/master/lib/tasks/scholarsphere.rake#L137


### Local authorities
* They're stored in a database table with columns:
 * local_authority_id
 * label
 * uri
* There's also a domain_terms table and a junction table linking the two; TODO: how is domain terms used?
 * model
 * term

Metadata fields are registered to the authorities in the model https://github.com/projecthydra/sufia/blob/master/sufia-models/app/models/concerns/sufia/generic_file/metadata.rb#L87

questions about the local authority model https://github.com/projecthydra/sufia/blob/master/sufia-models/app/models/local_authority.rb
* what does register_rdf do?



## Questioning Authority Implementation
