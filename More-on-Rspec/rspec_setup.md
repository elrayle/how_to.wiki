### Installing

#### Add rspec-rails gem to Gemfile

In Gemfile
```
group :development, :test do
  gem 'rspec-rails', '~> 3.0.2'
end
```

#### Install rspec-rails into the rails app

In terminal
```
$ bundle install
$ rails generate rspec:install
```


### Generating Tests
#### Auto-Generating rspec tests when running rails g xxx (model/controller/scaffold)

Once installed, rspec tests will be generated when you run rails g model/controller/scaffolding.
```
$ rails g model foo
    invoke  active_record`
    create    db/migrate/20140828172916_create_foos.rb
    create    app/models/foo.rb
    invoke    rspec
    create      spec/models`/foo_spec.rb

$ rails g controller foo
    create  app/controllers/foo_controller.rb
    invoke  erb
    create    app/views/foo
    invoke  rspec
    create    spec/controllers/foo_controller_spec.rb
    invoke  helper
    create    app/helpers/foo_helper.rb
    invoke    rspec
    create      spec/helpers/foo_helper_spec.rb
    invoke  assets
    invoke    coffee
    create      app/assets/javascripts/foo.js.coffee
    invoke    scss
    create      app/assets/stylesheets/foo.css.scss
```


#### Generating just the tests using rails g rspec:xxx (model/controller/scaffold)

You can use an rspec  generators to create new tests for models, controllers, and scaffolding. See full list of rspec generators for more information.
```
$ rails g rspec:model foo
    create  spec/models/foo_spec.rb

$ rails g rspec:controller foo
    create  spec/controllers/foo_controller_spec.rb

$ rails g rspec:scaffold foo
    create  spec/controllers/foos_controller_spec.rb
    create  spec/views/foos/edit.html.erb_spec.rb
    create  spec/views/foos/index.html.erb_spec.rb
    create  spec/views/foos/new.html.erb_spec.rb
    create  spec/views/foos/show.html.erb_spec.rb
    create  spec/routing/foos_routing_spec.rb
    invoke  rspec
    create    spec/requests/foos_spec.rb
```

### Writing Tests

#### Simple Test

Save the following test in file:  app/true_spec.rb
```
require 'rails_helper'
describe 'true' do
  it "should agree that true=true" do
    expect(true).to eq(true)
  end
end
```

Run the test

$ bundle exec rspec spec/true_spec.rb


#### Simple Model Test

Save the following model in file:  app/model/simple.rb
```
class Simple
  attr_accessor :foo
end
```

Save the following test in file:  spec/model/simple_spec.rb
```
require 'rails_helper'
RSpec.describe 'Simple' do
  let(:s) { Simple.new }
  it "should agree that true=true" do
    expect(true).to eq(true)
  end
  describe '#instance' do
    it "should be instantialable" do
      expect(s).not_to be_nil
    end
  end
  describe '#foo' do
    it "should have settable foo attribute" do
      s.foo = 'hello'
      expect(s.foo).to eq('hello')
    end
  end
end
```


Run the test
```
$ bundle exec rspec spec/models/simple_spec.rb
```


#### Simple Model in Subdir Test

Save the following model in file:  app/models/subdir/subdir_simple.rb
```
module Subdir
  class SubdirSimple
    attr_accessor :bar
  end
end
```


Save the following test in file:  spec/model/subdir/subdir_simple_spec.rb
```
require 'rails_helper'
RSpec.describe 'Subdir::Simple' do
  it "should agree that true=true" do
    expect(true).to eq(true)
  end
  
  let(:ss) { Subdir::SubdirSimple.new }

  describe '#instance' do
    it "should be instantialable" do
      expect(ss).not_to be_nil
    end
  end
  describe '#bar' do
    it "should have settable bar attribute" do
      ss.bar = 'world'
      expect(ss.bar).to eq('world')
    end
  end
end
```
_NOTE: The test should pass with the module statement commented out or uncommented._


Run the test
```
$ bundle exec rspec spec/models/subdir/subdir_simple_spec.rb
```


### Running Tests
#### Command Line

run all tests
```
$ bundle exec rspec spec
```

run all model tests
```
$ bundle exec rspec spec/models
```

run one test
```
$ bundle exec rspec spec/models/rdf_types/virtual_collection_rdf_spec.rb
```


### Common Errors
#### Error: tons of warnings
```
$ bundle exec rspec spec/simple_spec.rb
/Users/elr37/.rvm/gems/ruby-2.1.2@usecase1.1-rails4.1/gems/active-triples-0.2.2/lib/active_triples.rb:18: warning: shadowing outer local variable - class_name
/Users/elr37/.rvm/gems/ruby-2.1.2@usecase1.1-rails4.1/gems/sass-3.2.19/lib/sass/version.rb:5: warning: loading in progress, circular require considered harmful - /Users/elr37/.rvm/gems/ruby-2.1.2@usecase1.1-rails4.1/gems/sass-3.2.19/lib/sass.rb
from /Users/elr37/.rvm/gems/ruby-2.1.2@usecase1.1-rails4.1/bin/ruby_executable_hooks:15:in  `<main>'
from /Users/elr37/.rvm/gems/ruby-2.1.2@usecase1.1-rails4.1/bin/ruby_executable_hooks:15:in  `eval'
from /Users/elr37/.rvm/gems/ruby-2.1.2@usecase1.1-rails4.1/bin/rspec:23:in  `<main>'
from /Users/elr37/.rvm/gems/ruby-2.1.2@usecase1.1-rails4.1/bin/rspec:23:in  `load'
from /Users/elr37/.rvm/gems/ruby-2.1.2@usecase1.1-rails4.1/gems/rspec-core-3.0.4/exe/rspec:4:in  `<top (required)>'
...
```

**Solution:**  Clean up the output by removing --warnings from .rspec file.  After removal, the .rspec file should contain…
```
--color
--require spec_helper
```
_NOTE: Might want to take a deeper look at the warnings to see if any of them need to be fixed._

 
**The following applies ONLY if the app DOES NOT use ActiveRecord**
 

#### Error: schema.rb doesn't exist yet  (ONLY FOR APPS NOT USING ActiveRecord)
```
$ bundle exec rspec spec/simple_spec.rb
/Users/elr37/Documents/__DEVELOPMENT__/__RAILS/at-test-app/db/schema.rb doesn't exist yet. Run `rake db:migrate` to create it, then try again. If you do not intend to use a database, you should instead alter /Users/elr37/Documents/__DEVELOPMENT__/__RAILS/at-test-app/config/application.rb to limit the frameworks that will be loaded.
```
 
**Solution:**  Either go ahead and run the rake command OR if you aren't using ActiveModel, change the requires in config/application.rb.
 
Specific to Hyrax use of ActiveFedora

Old Requires...
```
require 'rails/all'
```
 

New Requires...

_NOTE: Commented out 'rails/all' to avoid including active_model.  Have to include others manually._
```
# require 'rails/all'
require "action_controller/railtie"
require "action_mailer/railtie"
require "active_resource/railtie"
require "rails/test_unit/railtie"
require "sprockets/railtie"
# END manual includes
```
 

#### Error: cannot load such file – active_resource/railtie  (ONLY FOR APPS NOT USING ActiveRecord)
```
$ bundle exec rspec spec/models/subdir/simple_subdir_spec.rb
/Users/elr37/Documents/__DEVELOPMENT__/__RAILS/use-case-1.1/config/application.rb:7:in `require': cannot load such file -- active_resource/railtie (LoadError)
from /Users/elr37/Documents/__DEVELOPMENT__/__RAILS/use-case-1.1/config/application.rb:7:in `<top (required)>'
...
```
 

**Solution:** Comment out require "active_resource/railtie"

_NOTE: Commented out 'rails/all' to avoid including active_model.  Have to include others manually._
```
# require 'rails/all'
require "action_controller/railtie"
require "action_mailer/railtie"
# require "active_resource/railtie"  # Causes cannot load ERROR in rails 2.1.2; May be required by earlier versions.
require "rails/test_unit/railtie"
require "sprockets/railtie"
# END manual includes
```
 

#### Error: uninitialized constant ActiveRecord (NameError)  (ONLY FOR APPS NOT USING ActiveRecord)
```
$ bundle exec rspec spec/models/subdir/simple_subdir_spec.rb
/Users/elr37/Documents/__DEVELOPMENT__/__RAILS/use-case-1.1/spec/rails_helper.rb:18:in `<top (required)>': uninitialized constant ActiveRecord (NameError)
from /Users/elr37/Documents/__DEVELOPMENT__/__RAILS/use-case-1.1/spec/models/subdir/simple_subdir_spec.rb:1:in `require'
...
```
 

**Solution:**  Comment out ActiveRecord::Migration statement in rails_helper.rb

* Checks for pending migrations before tests are run.
* If you are not using ActiveRecord, you can remove this line.
* ActiveRecord::Migration.maintain_test_schema!  # Causes uninitialized constant ActiveRecord in rails 2.1.2; May be required by earlier versions

 

Test rails console   (ONLY FOR APPS NOT USING ActiveRecord)

Error: 'method_missing': undefined method 'active_record'
```
$ rails c
/Users/elr37/.rvm/gems/ruby-2.1.2@usecase1.1-rails4.1/gems/railties-4.1.1/lib/rails/railtie/configuration.rb:95:in `method_missing': undefined method `active_record' for #<Rails::Application::Configuration:0x007fbde36a6960> (NoMethodError)
from /Users/elr37/Documents/__DEVELOPMENT__/__RAILS/use-case-1.1/config/environments/development.rb:23:in `block in <top (required)>'
...
```
 

**Solution:** Comment out config.active_record.migration_error

* Raise an error on page load if there are pending migrations.
* `config.active_record.migration_error = :page_load`

 
