This is under construction.  At this time, it is mostly a list of topics to cover.  As topics are covered, you will see the text in the list turned into links to other wiki pages or documentation sources

### Models

* [Understanding Admin Sets and Collections](https://samvera.github.io/collection-overview.html)
* Works
* FileSets and Files
* [Relationships](https://github.com/samvera/hyrax/wiki/Relationships-Development-Pattern)

### Patterns

* Model-View-Controller
* [Presenters and Views](https://github.com/samvera/hyrax/wiki/Presenters-and-Views-Development-Pattern)
* Forms and Change Sets
* [Publish-Subscribe](https://github.com/samvera/hyrax/wiki/Publish-Subscribe-Development-Pattern)
* [Transactions](https://github.com/samvera/hyrax/wiki/Transactions-Development-Pattern)
* Search Builders for Blacklight Solr
* Accessing Solr outside of Blacklight
* [Custom Queries](https://github.com/samvera/hyrax/wiki/Custom-Queries-Development-Pattern)
* Abilities and Permissions


### Deprecating Patterns

* [Actor Stack](https://github.com/samvera/hyrax/tree/v3.0.2/app/actors/hyrax/actors) - Being replaced by [Transactions](https://github.com/samvera/hyrax/wiki/Transactions-Development-Pattern)
* Forms - Forms that `include HydraEditor::Form` are being replaced by Valkyrie Change Sets by extending `< Hyrax::ChangeSet`.  Both are in the [forms](https://github.com/samvera/hyrax/tree/main/app/forms/hyrax/forms) directory.
* Specs - prefer `FactoryBot.create` or `FactoryBot.build` over `create` or `build`.  If you are editing a spec, you can help this transition by adding `FactoryBot.` to `create` and `build` statements.


### Deprecated Patterns

* [Callbacks](https://github.com/samvera/hyrax/blob/v3.0.2/app/services/hyrax/callbacks.rb) - Replaced by [Publish-Subscribe](https://github.com/samvera/hyrax/wiki/Publish-Subscribe-Development-Pattern)

