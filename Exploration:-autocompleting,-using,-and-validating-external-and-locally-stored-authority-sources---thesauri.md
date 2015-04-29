## Sufia Implementation (current functionality)
Example: the location field uses autocomplete by default. However, the field is not invalid when you enter an value.

### Autocomplete logic
https://github.com/projecthydra/sufia/blob/master/app/assets/javascripts/sufia/edit_metadata.js
* notable lines: 
 * 6: (getJSON authorities/generic_files
 * 21: a note that geonames is externally hosted. Is that why it works out of the box? There must be another way of populating authority data.
 * 52: subject is also set up to autocomplete. that doesn't happen out-of-the-box so what needs to be done?


### Local authorities
* They're stored in a database table with columns:
 * local_authority_id
 * label
 * uri


## Implementation: Questioning Authority
