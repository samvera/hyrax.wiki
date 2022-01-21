# Issue Fixes

* [#5261](https://github.com/samvera/hyrax/issues/5261) - Create default admin set for non-wings adapters
* [#5272](https://github.com/samvera/hyrax/issues/5272) - Create Collection button missing when collection model is PcdmCollection
* [#5248](https://github.com/samvera/hyrax/issues/5248) - Remove generated feature tests for AF based work types [solution is not removal but marking test as pending]
* [#5281](https://github.com/samvera/hyrax/issues/5281) - Newly created Hyrax::PcdmCollection not in dashboard -> collections

# Analytics Improvements

* [#4564](https://github.com/samvera/hyrax/issues/4564) - Thinking about analytics 
* [#4530](https://github.com/samvera/hyrax/issues/4530) - Analytics Graph is not responsive on mobile devices
* [#3551](https://github.com/samvera/hyrax/issues/3551) - Work stats page discrepancy in the dates on mouseover for pageviews chart
* [#2542](https://github.com/samvera/hyrax/issues/2542) - Clarity on what a pageview is and what a download is and how they are generated
* Provide a NullAnalyticsParser if no analytics provider is given ([#5284](https://github.com/samvera/hyrax/pull/5284))
* Support previous yaml config structure for Analytics ([#5315](https://github.com/samvera/hyrax/pull/5315))

# Valkyrie Work

* Add transactions for creating an admin set (connected to issue [#5130](https://github.com/samvera/hyrax/issues/5130)) ([#5268](https://github.com/samvera/hyrax/pull/5268))
* Add validations for required fields to pcdm_collection_form ([#5274](https://github.com/samvera/hyrax/pull/5274))
* Test creation of collections when valkyrie resource & fix failures ([#5267](https://github.com/samvera/hyrax/pull/5267))
* Fix failure to forward to collection edit after create for PcdmCollection ([#5283](https://github.com/samvera/hyrax/pull/5283))
* Temporarily skip thumbnail for PcdmCollection ([#5287](https://github.com/samvera/hyrax/pull/5287))

# Documentation Improvements

* Adding to troubleshooting section ([#5262](https://github.com/samvera/hyrax/pull/5262))

# Log4J CVE addressed
* Update Solr version to 8.11.1 in Chart to more permanently address the log4j CVE) (commit: https://github.com/samvera/hyrax/commit/4ad489f437073a2eae88a13c717744be092a47d1)

# Other

* Add a list of actions that Hyrax::Ability defines rules for ([#5260](https://github.com/samvera/hyrax/pull/5260))
* Bump engine cart cache ([#5269](https://github.com/samvera/hyrax/pull/5269))
* Update dassie schema to include new hyrax_default_administrative_set table ([#5270](https://github.com/samvera/hyrax/pull/5270))
* CI: use new orb bundle command ([#5319](https://github.com/samvera/hyrax/pull/5319))
* Adds workflow to trigger nurax deploy on push ([#5253](https://github.com/samvera/hyrax/pull/5253))
* Do not get all collections for dashboard ([#5325](https://github.com/samvera/hyrax/pull/5325))
* Fix dashboard/my/collections when default admin set table doesn’t exist ([#5328 ](https://github.com/samvera/hyrax/pull/5328))