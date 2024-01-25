Here are the steps to upgrade from Hyrax 2.x to Hyrax 3.6 

These instructions are based on [release notes](https://github.com/samvera/hyrax/releases/tag/v3.0.0) to hyrax 3.6.

1. Update Gemfile to specify these gems:
```
gem ‘bundler' 
gem 'active-fedora’
gem 'hyrax', '3.0.0'
gem 'dry-monads', '1.4.0' 
gem 'puma', '~> 5.6'
gem 'psych', '< 4’
gem “okcomputer"
run bundle update
```

2. Run Rails DB Migrations:
```
rails hyrax:install:migrations
If you have any Solrizer calls in your overwrites or test you will need to replace them with
ActiveFedora::Indexing
```

3. Universal Viewer switching to YARN

```
yarn install or rake assets:precompile
```

4. If you use RIIIF you will need to adjust initializer
```
config/initializers/hyrax.rb
config.iiif_image_url_builder = lambda do |file_id, base_url, size, format|
```
5. TinyMCE Config File
```
Remove link from the call.
```

6.  Using Diff Checkers and the Hyku left_v_right script : [https://raw.githubusercontent.com/scientist-softserv/hyku-tools/main/bin/left_v_right](https://raw.githubusercontent.com/scientist-softserv/hyku-tools/main/bin/left_v_right).  You can identify which files are only in the application, which files are only in the engine, and which files are in both. [https://github.com/scientist-softserv/hyku-tools#reviewing-repositories](https://github.com/scientist-softserv/hyku-tools#reviewing-repositories)

7. View Overwrites
In many of our institutions we have view overwrites that make calls to methods that are no longer there.
```
def create_work_presenter
    Deprecation.warn(self, "The `create_work_presenter` helper is deprecated " \
                           "for removal in Hyrax 3.0. The work selector has " \
                           "been removed the masthead in Hyrax 2.1.")

    Hyrax::SelectTypeListPresenter.new(current_user)
  end
```

This method was added to all the required controllers Homepage, User, Static, Catalog, ClassifyConcern.  Something like this
```
require Hyrax::Engine.root.join('app/controllers/hyrax/users_controller.rb')
module Hyrax
  class UsersController < ApplicationController
    include Blacklight::SearchContext
    def user_work_count(user)
      Hyrax::WorkRelation.new.where(DepositSearchBuilder.depositor_field => user.user_key).count
    end

    def create_work_presenter
      Hyrax::SelectTypeListPresenter.new(current_user)
    end
   end
end
```

8. Metadata Overwrites
     1. Rights_Notes
     1. Abstract
     1. Alternative_Title
     1. Multiple v Singular

If you overwrite this file : app/models/concerns/hyrax/basic_metadata.rb you will need to add in these new Basic Fields

Share upgrade experience

Report on steps you took in addition to the above instructions