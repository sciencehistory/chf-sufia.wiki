Resources
* https://github.com/psu-stewardship/scholarsphere/wiki/Migration-to-PCDM
* https://github.com/projecthydra/sufia/issues/1751

Steps
* Built a box using the ansible scripts, omitting the last role (app-config). Don't bother starting apache.
* Check out our repo.
* change resque-pool init script to point to the location of our repo.
* update gemfile:
 * sufia master
 * use kaminari_route_prefix instead of jcoyne's fork of Kaminari
 * remove any pinned versions of Hydra-based gems
