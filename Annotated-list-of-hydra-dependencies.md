Here's my take. The hydra wiki has some [related documentation](https://wiki.duraspace.org/display/hydra/Hydra+Stack+-+The+Hierarchy+of+Promises).

There are two github orgs; most gems are in the first but a couple are in the second:
* https://github.com/projecthydra
* https://github.com/projecthydra-labs

* active_fedora interacts with both Fedora and Solr. Storing / retrieving objects Fedora objects, keeping them indexed in Solr as it goes along.
* curation_concerns is a rails engine giving a full repository application with minimal styling and UI.
* sufia is built on curation concerns and adds more UI design, features, and options.
* hydra-editor builds on the popular simple_forms gem with some new input definitions and other stuff
* labs/questioning_authority (gem name `qa`) provides standard RESTful routes for querying authorities defined in config files, APIs, databases, and anything else someone has coded up.
* hydra-role-management I haven't looked at this in a while
* solrizer wraps indexing logic so you never have to actually use solr; schema.xml is initialized with a bunch of dynamic field definitions to make this possible.
* labs/hydra-batch-edit provides batch edit functionality, but is due for replacement probably directly in sufia.
* hydra-works / hydra-pcdm implement PCDM for the hydra stack.
* Hydra-derivatives, hydra-file_characterization encapsulate their eponymous tasks.
* active_fedora-noid mints nice, opaque IDs. Fedora's default IDs are very long and unattractive.
* hydra vs hydra-head; can never get a handle on the difference between these gems. One is an engine? One just documents versions of other gems that are known-good together? Or something.
* cbeer/solr_wrapper and cbeer/fcrepo_wrapper
* flipflop is a feature flipper for the admin panel which we haven't activated yet.