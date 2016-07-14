Resources
* https://github.com/psu-stewardship/scholarsphere/wiki/Migration-to-PCDM
* https://github.com/projecthydra/sufia/issues/1751

Steps (upgrading on a new box)
* Build box using our ansible scripts, omitting the last role (app-config). Don't bother starting apache.
* Check out our repo.
* bundle install
* run tests.
* upgrade rails to at least 4.2.6
* update gemfile:
 * sufia master
 * use kaminari_route_prefix instead of jcoyne's fork of Kaminari
 * remove any pinned versions of Hydra-based gems
 * add gem 'resque-pool'
 * general clean-up
 * bundle update
* remove unused config options in `config/intializers/sufia.rb`
 * fits_to_desc_mapping (https://github.com/projecthydra/sufia/commit/18ff1012604d6fc8e52fe0a70bae1de2067b300e)
 * queue (https://github.com/projecthydra/sufia/commit/350794743bfec2f56d25d60fdd759ac709fedd85)
 * cc_licenses and resource_types both moved to authorities in curation concerns. You need to move them to config/authorities/ if you have overridden these (the files will be created for you when you install curation_concerns. note that if you're using non-schema.org URIs for resource types, you can put those in the id: field of the authority config file.
 * from_email # contact form now uses the user-provided email address as the from address.
 * note you can put curation_concerns overrides in sufia.rb since they get merged.
* Hey, there was a blacklight upgrade (5 to 6) in there. If you notice a complaint about `blacklight_for` in config/routes.rb here is the documentation on that upgrade. https://github.com/projectblacklight/blacklight/releases/tag/v6.0.0
* To avoid route and config errors in the next step:
 * Delete all devise routes, blacklight routes, sufia routes, questioning_authority, hydraeditor, and root routes. You'll be left just with whatever you have added personally to the routes config.
 * also add a newline at the end of config/initializers/mime_types.rb
* bundle exec rails g sufia:install
 * this also runs sufia:upgrade700 generator
 * sift through diffs
  * personally i deleted all the solr_wrapper stuff since that's not part of my dev setup.
  * when unsure, compare with sufia's .internal_test_app. also check your own git blame.
* bin/rake db:migrate RAILS_ENV=test
* bundle exec rails g sufia:work GenericWork
 * or name it anything else you want.
 * wraps curation_concerns:work, adds additional stuff.
* migrate GenericFile stuff to GenericWork locations
 * models
 * controllers

* TODO: what exactly are the differences in data values between s6 genericfile and s7 genericwork
* TODO: qa stuff is placed in 'authorities'; need to change js files as well as config file location.
* TODO: what are the implications of "NOTE: derivatives are served from the filesystem in Sufia 7, which is a difference from earlier versions of Sufia."
* TODO: check config/locales/en.yml vs config/locales/sufia.en.yml 
* TODO change resque-pool init script to point to the location of our repo.
* TODO check all predicates between versions.
* TODO: move predicates out of config files? DRY vs. legibility
* TODO: pull out metadata from model, replace provided fields.
* TODO: make rights single-valued again. https://github.com/chemheritage/chf-sufia/blame/sufia6/app/views/records/edit_fields/_rights.html.erb
* TODO: increase size of rights box again: https://github.com/chemheritage/chf-sufia/blob/sufia6/app/views/records/edit_fields/_resource_type.html.erb

# copy/paste from PSU
(it looks like I'm doing things in a slightly different order.)

* app/models
  * You can name your primary work type anything you want; see https://github.com/projecthydra/sufia/commit/9dca45ca9c4343996e1361755aa71f9edfe3f097 - here we will use GenericWork
  * basically, just make these look like .internal_test_app in Sufia
  * rename your GenericFile class to GenericWork
* app/controllers
  * move your GenericFilesController and tests to CurationConcerns::GenericWorksController
  * new location is app/controllers/curation_concerns/generic_works_controller.rb (generated previously)
  * note: projecthydra/sufia#1829
  * removed homepage controller
* related files
  * if you were using them, you'll need to roll your own now
  * these were formally files uploaded in the same Batch
  * removed in Sufia 7
* app/jobs
  * convert existing jobs to use Active::Job
  * update jobs inheriting from ContentEventJob and EventJob
* remove all CSS and JS overrides
  * we're opting to do this as an initial step to see where our application falls within the new UI
  * planning to add back CSS and JS overrides as needed
* app/views
  * stats removed from our dashboard
  * user profile tab removed
  * homepage views are now under app/views/sufia
  * removed the word cloud
* batch_edit
  * update to >= 2.0.2
  * run `rails g hydra_batch_edit:install`
  * remove require in application.css
* helpers
``` ruby
  include Blacklight::BlacklightHelperBehavior
  include Blacklight::CatalogHelperBehavior
  include CurationConcerns::MainAppHelpers
  include Sufia::BlacklightOverride
  include Sufia::SufiaHelperBehavior
``` 
  * application require a a `SufiaHelper`

* add `require 'resque/server' to config/routes.rb
* run simple_form generator
* run backlight gallery generator
* nuke all CSS and replace with .internal_test_app defaults
* remove any config/initializer/*secret* files use only config/secrets.yml
* copy new initializers such as `simple_form` and `simple_form_bootstrap`
* convert any existing indexers to use class attributes on your models
* update `config/intializers/mime_types.rb`
* merge options from curation_concerns.rb config into `config/initializers/sufia.rb`


