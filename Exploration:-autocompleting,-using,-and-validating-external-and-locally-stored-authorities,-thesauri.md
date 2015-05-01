## Sufia Implementation (current functionality)
Example: the location field uses autocomplete by default. However, the field is not invalid when you enter a missing value.

### Autocomplete logic
https://github.com/projecthydra/sufia/blob/master/app/assets/javascripts/sufia/edit_metadata.js
* uses [jqueryui autocomplete](http://api.jqueryui.com/autocomplete)
* notable lines: 
 * 6:  source is a locally-hosted json endpoint authorities/generic_files/
    * [controller for that endpoint](https://github.com/projecthydra/sufia/blob/7eaeef5e197b14b401e01fc52d55b1125a787f94/app/controllers/authorities_controller.rb) is straightforward 
 * 21: a note that geonames is externally hosted. This is why it works out of the box.
 * 52: subject, language are configured to autocomplete.
    * Use the LocalAuthority harvest methods to populate the database. See https://github.com/psu-stewardship/scholarsphere/blob/master/lib/tasks/scholarsphere.rake#L137
* CSS ID assigned at https://github.com/projecthydra/hydra-editor/blob/1b9673b11ff47f7f9c7916aa23272c88b5cf218b/app/inputs/multi_value_input.rb#L74

### Local authorities
See also [Hector's writeup](https://github.com/projecthydra/sufia/wiki/Domain-Terms-tables)!

* They're stored in a local_authorities database table with columns:
 * id
 * name
* Actual entries are in local_authorities_entries (except subjects, which has its own table) with columns
 * local_authority_id
 * label
 * uri
* There's also a domain_terms table and a junction table linking it to local_authorities
 * model (e.g. 'generic_file')
 * term (e.g. 'language', 'resource_type', 'subject')

Metadata fields are registered to the authorities in the model https://github.com/projecthydra/sufia/blob/master/sufia-models/app/models/concerns/sufia/generic_file/metadata.rb#L87

local authority model https://github.com/projecthydra/sufia/blob/master/sufia-models/app/models/local_authority.rb

Note, the subjects table is never actually populated. See this [mysteriously closed issue 322](https://github.com/projecthydra/sufia/issues/322).

### Try it
```
$ cd /tmp
$ wget http://www.lexvo.org/resources/lexvo_2013-02-09.rdf.gz
$ gunzip lexvo_2013-02-09.rdf.gz
$ rails c
> vocabs = ["/tmp/lexvo_2013-02-09.rdf"]
> LocalAuthority.harvest_rdf('lexvo_languages', vocabs, format:'rdfxml', predicate: RDF::URI("http://www.w3.org/2008/05/skos#prefLabel"))
```
I used the task names from scholarsphere's rake tasks as the first argument to harvest_rdf. Not sure how arbitrary this value can be.

## Questioning Authority Implementation
https://github.com/projecthydra-labs/questioning_authority



* [relevant hydra-tech thread](https://groups.google.com/forum/#!searchin/hydra-tech/questioning_authority%7Csort:date/hydra-tech/mdA6qZEKr-U/tcn8BqS--JcJ)
