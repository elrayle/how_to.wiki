This document includes structures of `expect` statements for common or not often used complex tests.

### Setup Notes
* [Installing RSpec](https://github.com/elrayle/how_to/wiki/More-on-Rspec/rspec_setup.md#installing)
* [Generating Tests](https://github.com/elrayle/how_to/wiki/More-on-Rspec/rspec_setup.md#generating_tests)
* [Writing Tests](https://github.com/elrayle/how_to/wiki/More-on-Rspec/rspec_setup.md#writing_tests)
* [Running Tests](https://github.com/elrayle/how_to/wiki/More-on-Rspec/rspec_setup.md#Running_tests)

 

### Arrays
PASS
```
expect([1,2,3]).to eq [1,2,3]           # ORDERED

expect([1,2,3]).to match_array [3,2,1]  # UNORDERED
expect([1,2,3]).to match_array [1,3]    # SUBSET

expect([1,2,3]).to include(2,1,3)       # UNORDERED
expect([1,2,3]).to include(1,3)         # SUBSET
```

FAIL
```
expect([1,2,3]).to match_array [1,2,4]) # EXTRA ITEM
expect([1,2,3]).to include(1,4)         # EXTRA ITEM
```


### Pattern Matching with REGEX
Test patterns at...  http://rubular.com/

```
expect("foobar").to match /oba/
```

Adding a variable's value to the pattern string
```
x=bar
expect("foobar").to match /foo#{Regexp.quote(x)}/
```

Testing for " inside a string
```
x="{\"id\": 3}"
expect(x).to match /{\"id\": 3}/   
```
_NOTE: This pattern will fail at http://rubular.com/.  It requires `/{\\\"id\\\":3}/`_

Testing for / inside a string
```
x="http://www.example.com/message"
expect(x).to match /http:\/\/www.example.com\/message/
```

### Testing for true/false
```
expect(actual).to be_truthy  # passes if actual is truthy (not nil or false) 
expect(actual).to be true    # passes if actual == true 
expect(actual).to be_falsy   # passes if actual is falsy (nil or false) 
expect(actual).to be false   # passes if actual == false 
expect(actual).to be_nil     # passes if actual is nil 
expect(actual).to_not be_nil # passes if actual is not nil
```

### Migrate test database
```
# --- migrate test db
rake db:migrate RAILS_ENV=test
```

### allow().to receive().with().and_return

#### allow receive hash key
example mocks `term_controller.params`
```
allow(term_controller).to receive(:params).with(:name).and_return("My Name")
```

example mocks `request.path_parameters[:action]` # "search"
```
allow(request).to receive_message_chain(:path_parameters, :[]).with(:action).and_return("search")
```

#### allow message chain with arguments

works with allow and expect
```
expect_any_instance_of(Hyrax::SolrQueryService).to receive(:with_model).with(model: ::Collection).once.and_return(inst_with_model = double)
expect(inst_with_model).to receive(:with_field_pairs).with(field_pairs: field_pairs, join_with:  OR ).once.and_return(inst_with_full_query = double)
expect(inst_with_full_query).to receive(:get_objects).with(use_valkyrie: true).once.and_return(collections)
```

with arguments for multiple instances of the same class (works with allow and expect)
```
expect(Hyrax::SolrQueryService).to receive(:new).and_return(inst1 = double, inst2 = double) # first matching call return inst1, second matching call returns inst2
expect(inst1).to receive(:with_model).with(model: ::Collection).and_return(inst1_with_model = double)
expect(inst1_with_model).to receive(:with_field_pairs).with(field_pairs: field_pairs, join_with: ' OR ').and_return(inst1_with_full_query = double)
expect(inst1_with_full_query).to receive(:get_objects).with(use_valkyrie: true).and_return(collections)
expect(inst2).to receive(:with_model).with(model: ::Collection).and_return(inst2_with_model = double)
expect(inst2_with_model).to receive(:with_field_pairs).with(field_pairs: field_pairs_for_col2, join_with: ' OR ').and_return(inst2_with_full_query = double)
expect(inst2_with_full_query).to receive(:get_objects).with(use_valkyrie: true).and_return([collection2])
```

####  stub config setting
```
allow(QaServer).to receive_message_chain(:config, :suppress_performance_gathering?).and_return(true)
```

#### specific override with default calling original
First set the default to call original.  Then set the specific override condition(s).
```
allow(persister).to receive(:save).and_call_original
allow(persister).to receive(:save).with(resource: instance_of(Hyrax::AdministrativeSet)).and_raise(RuntimeError)
```

### Stub an environment variable
```
before { stub_const("ENV", "MAX_PERFORMANCE_CACHE_SIZE" => "8 gb") }
```
