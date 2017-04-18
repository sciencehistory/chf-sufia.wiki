# WIP branches

* [admin-role](https://github.com/chemheritage/chf-sufia/tree/admin-role): commits containing a rake task that creates an admin user, locking down resque dashboard to admin-only
  * see also related / previous work live in master:
    * 039ea83 Add user roles (hydra-role-management) 
    * 43bdac9 Define admin role
    * I started to revert these two commits but never merged that branch ([no-admin](https://github.com/chemheritage/chf-sufia/commits/no-admin))
* [date-refactor](https://github.com/chemheritage/chf-sufia/commits/date-refactor): WIP: totally broken start at using hash uris for nested attributes.
* agent branch holds a [commit creating an agent object](https://github.com/chemheritage/chf-sufia/commit/62426407c6a94c694b1ff6584ec0b248fa249d60) to use for maker fields
* sse-debug: a commit bringing in better-errors gem

# Work complete branches
These feature branches were merged via squashed commits; branches remain in case the separate commit histories might be useful.
* sierra
* [dates](https://github.com/chemheritage/chf-sufia/compare/dates) expanded version of 987f65ae786e38b44312de5e3c45378d5c6ba7fe 

# Bookmark branches
These feature branches are merged but have been shared as links to others or are generally useful as bookmarks.
* s7up: where work happened in upgrading from sufia 6 to sufia 7, until it was merged into master.
* sufia6: this is where we were right before migrating from sufia 6 to sufia 7
