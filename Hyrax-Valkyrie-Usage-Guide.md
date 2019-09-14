As of 3.0.0 Hyrax has limited experimental support for [Valkyrie](https://github.com/samvera/valkyrie/wiki) as a replacement for `ActiveFedora`. This is provided through an internal Valkyrie adapter called [`Wings`](https://github.com/samvera/hyrax/blob/master/lib/wings.rb) (for "Hyrax-on-Wings").

This guide aims to document recommended use of Valkyrie for Hyrax-based applications, and internally within the Hyrax code base. For now, it will also document known limitations of the Wings adapter.

## Adapters

Hyrax currently supports **only** the internal `Wings` adapter. This is necessary since the majority of the code base still uses the legacy ActiveFedora models and support code. `Wings` targets full compatibility with this code by using ActiveFedora internally. Hyrax sets this adapter as the `Valkyrie.config.metadata_adapter` on start-up.

### Using the Hyrax adapters

Throughout Hyrax, we use localized methods to retrieve the metadata and storage adapters, persisters, and query services. For downstream applications, these methods are the preferred way of retrieving these Valkyrie components. Using them guarantees that the application will use the same components for these tasks as are used by Hyrax, even if Hyrax's defaults change.

These methods are:

  - `Hyrax.persister`
  - `Hyrax.metadata_adapter`
  - `Hyrax.storage_adapter`
  - `Hyrax.query_service`

## Models

### Casting ActiveFedora models to Valkyrie

Existing `ActiveFedora` models are extended with `Wings::Valkyrizable` this adds a method `#valkyrie_resource` which can be used to retrieve an equivalent resource for any given model instance.

```ruby
work     = GenericWork.create(title: ['Comet in Moominland'])
resource = work.valkyrie_resource

resource.title # => ["Comet in Moominland"]
resource.title = ["Mumintrollet på kometjakt"]

Hyrax.persister.save(resource: resource)

work.reload
work.title # => ["Mumintrollet på kometjakt"]
```

## Indexing

## Permissions

**This content is dependent on merge of [#3938](https://github.com/samvera/hyrax/pull/3938).**

 Hyrax permissions are managed via [Access Control List](https://en.wikipedia.org/wiki/Access-control_list) (ACL) style permissions. These are managed by `Hyrax::AccessControl` resources which, in turn, contain sets of `Hyrax::Permission` resources. `Hyrax::AccessControl` points back to any `Hyrax::Resource` via its `#access_to` attribute.

The `Permission` objects associated with a `Resource` via `AccessControl` are **the canonical** rules for access throughout the system.

### Using Permissions

To support ergonomic use, Hyrax provides a variety of systems for manipulating access controls. These can be thought of as layers or projections on the base-truth ACLs:

    - "visibility" supports the generic "public", "institutional", and "restricted" access groups available in the UI.
    - "*_users/*_groups" supports setting mode/agent pairs with a simple DSL via `Hyrax::PermissionManager`
    - `Hyrax::AccessControlList` provides a DSL for managing ACL entries directly.

#### Visibility

#### Permission Manager

#### Access Control List

### Querying access control for a `Resource`

Hyrax provides a custom query for finding the `AccessControl` for any given resource in the form of `find_access_control_for(resource:)`. 