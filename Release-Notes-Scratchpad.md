# Issue Fixes

* [#5261](https://github.com/samvera/hyrax/issues/5261) - Create default admin set for non-wings adapters
* [#5272](https://github.com/samvera/hyrax/issues/5272) - Create Collection button missing when collection model is PcdmCollection
* [#5248](https://github.com/samvera/hyrax/issues/5248) - Remove generated feature tests for AF based work types [solution is not removal but marking test as pending]
* [#5281](https://github.com/samvera/hyrax/issues/5281) - Newly created Hyrax::PcdmCollection not in dashboard -> collections
* Fix SerializationError in Regenerate Derivatives task ([#5296](https://github.com/samvera/hyrax/pull/5296))

# Analytics Improvements (PR [#5089](https://github.com/samvera/hyrax/pull/5089))

* [#4564](https://github.com/samvera/hyrax/issues/4564) - Thinking about analytics
* [#4530](https://github.com/samvera/hyrax/issues/4530) - Analytics Graph is not responsive on mobile devices
* [#3551](https://github.com/samvera/hyrax/issues/3551) - Work stats page discrepancy in the dates on mouseover for pageviews chart
* [#2542](https://github.com/samvera/hyrax/issues/2542) - Clarity on what a pageview is and what a download is and how they are generated
* [#2566](https://github.com/samvera/hyrax/issues/2566) - Single Work Analytics Page 
* Provide a NullAnalyticsParser if no analytics provider is given ([#5284](https://github.com/samvera/hyrax/pull/5284))
* Support previous yaml config structure for Analytics ([#5315](https://github.com/samvera/hyrax/pull/5315))

# Valkyrie Work

* Valkyrie characterization and File attachment (#5321, #5323, #5324)
* Add transactions for creating an admin set (connected to issue [#5130](https://github.com/samvera/hyrax/issues/5130)) ([#5268](https://github.com/samvera/hyrax/pull/5268))
* Add validations for required fields to pcdm_collection_form ([#5274](https://github.com/samvera/hyrax/pull/5274))
* Test creation of collections when valkyrie resource & fix failures ([#5267](https://github.com/samvera/hyrax/pull/5267))
* Fix failure to forward to collection edit after create for PcdmCollection ([#5283](https://github.com/samvera/hyrax/pull/5283))
* check Collection `create_any` permissions based on the configured Collection model class (permissions) (#5273) 
* Temporarily skip thumbnail for PcdmCollection ([#5287](https://github.com/samvera/hyrax/pull/5287))
* Fix indexing of RDF Types in ValkyrieFileSetIndexer (#5297)
* wings: add an error message for a wings/fedora-specific error (#5322)

# Documentation Improvements

* Adding to troubleshooting section ([#5262](https://github.com/samvera/hyrax/pull/5262))
* Add a list of actions that Hyrax::Ability defines rules for ([#5260](https://github.com/samvera/hyrax/pull/5260))

# Helm Chart Improvements
* Update Solr version to 8.11.1 in Chart ([#5302](https://github.com/samvera/hyrax/pull/5302))

# Other

* make the member presenter factory for WorkShowPresenter configurable (#5265)
* Adds workflow to trigger nurax deploy on push ([#5253](https://github.com/samvera/hyrax/pull/5253))
* Do not get all collections for dashboard ([#5325](https://github.com/samvera/hyrax/pull/5325))
* Fix dashboard/my/collections when default admin set table doesn’t exist ([#5328 ](https://github.com/samvera/hyrax/pull/5328))
* Reduce usage of `SearchBuilder#where` (replace with `#with` in some QA services) (#5312)
* Pass through `Hyrax::Controller#search_builder_class` and `#repository` for Blacklight 7 compatibility (#5306)
* Add `#blacklight_config` to `Hyrax::RestrictionService` (#5306)
* don't attempt to save `AF::WithMetadataMetadataNode#file_hash`, which is an internal property for fcrepo (#5320)