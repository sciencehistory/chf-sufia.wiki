Resources
* https://github.com/psu-stewardship/scholarsphere/wiki/Migration-to-PCDM
* https://github.com/projecthydra/sufia/issues/1751

Steps (upgrading on a new box)
* Built a box using the ansible scripts, omitting the last role (app-config). Don't bother starting apache.
* Check out our repo.
* # do later? # change resque-pool init script to point to the location of our repo.
* bundle install
* add cbeer/solr_wrapper and cbeer/fcrepo_wrapper to app for testing.
 * reference: the sufia generator does this now: https://github.com/projecthydra-labs/lerna/commit/3067af85de261574fd12498152483fec86105e66
 * `$ cp -r ~/src/sufia/.internal_test_app/solr .`
* set up test core on solr5

 * use solr_wrapper and fcrepo_wrapper?
 * try to keep doing it with the installed solr and fedora?
* run tests.
* upgrade rails to at least 4.2.4
* update gemfile:
 * sufia master
 * use kaminari_route_prefix instead of jcoyne's fork of Kaminari
 * remove any pinned versions of Hydra-based gems
 * add gem 'resque-pool'
 * general clean-up
 * bundle install
* remove unused config options in `config/intializers/sufia.rb`
 * fits_to_desc_mapping (https://github.com/projecthydra/sufia/commit/18ff1012604d6fc8e52fe0a70bae1de2067b300e)
 * queue (https://github.com/projecthydra/sufia/commit/350794743bfec2f56d25d60fdd759ac709fedd85)
 * comment out some that have been moved -- TODO check later so you can make sure you don't lose changes:
  * cc_licenses and resource_types both moved to authorities in curation concerns https://github.com/projecthydra/curation_concerns/tree/master/lib/generators/curation_concerns/templates/config/authorities
  * from_email





TODO: implications of "NOTE: derivatives are served from the filesystem in Sufia 7, which is a difference from earlier versions of Sufia."



# copy/paste from PSU
(it looks like I'm doing things in a slightly different order.)

* app/models
  * You can name your primary work type anything you want; see https://github.com/projecthydra/sufia/commit/9dca45ca9c4343996e1361755aa71f9edfe3f097 - here we will use GenericWork
  * basically, just make these look like .internal_test_app in Sufia
  * rename your GenericFile class to GenericWork
* bundle exec rails g curation_concerns:work GenericWork
  * this will fail on `config/initializers/curation_concerns.rb` see projecthydra/sufia#1818
  * copy from Sufia's .internal_test_app as needed
* bundle exec rails g curation_concerns:install
  * this may do this the same as above
* bundle exec rails g sufia:upgrade700
  * keep new files
  * note new migration files
  * discard any changes previously applied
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


