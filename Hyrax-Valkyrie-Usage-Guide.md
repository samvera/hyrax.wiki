As of 3.0.0 Hyrax has limited experimental support for [Valkyrie](https://github.com/samvera/valkyrie/wiki) as a replacement for `ActiveFedora`. This is provided through an internal Valkyrie adapter called [`Wings`](https://github.com/samvera/hyrax/blob/master/lib/wings.rb) (for "Hyrax-on-Wings").

This guide aims to document recommended use of Valkyrie for Hyrax-based applications, and internally within the Hyrax code base. For now, it will also document known limitations of the Wings adapter.

## Adapters

Hyrax currently supports **only** the internal `Wings` adapter. This is necessary since the majority of the code base still uses the legacy ActiveFedora models and support code. `Wings` targets full compatibility with this code by using ActiveFedora internally.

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