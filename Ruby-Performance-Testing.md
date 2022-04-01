## Benchmarking

[Benchmark module](https://docs.ruby-lang.org/en/3.0/Benchmark.html) (official Ruby 3.0 docs)

---
## Profiler

**References**
* [youtube presentation on ruby-prof](https://www.youtube.com/watch?v=DaK-eyAMmdc)
  * (10:02) command line example
  * (14:07) in code API example
* [github project for ruby-prof](https://github.com/ruby-prof/ruby-prof)

### Usage

#### Command Line

Basic execution providing flat output...
```
ruby-prof program_name.rb
```

Basic execution providing output options...
```
ruby-prof program_name.rb --filesprofile.html --printer-graph_html program_name.rb
```

#### API Usage

In the file you want to profile or create a profile class and make calls to code to profile, include the following to start and stop profiling.
```
require 'ruby-prof'
RubyProf.start

# CODE TO EXECUTE FOR PROFILING

result = RubyProf.stop
File.open( "profile_results.txt", "w") do |file|
  RubyProf::GraphPrinter.new(result).print(file)
end
```

See [ruby-prof Printers](https://github.com/ruby-prof/ruby-prof#printers) for a list of other printers you can use as output.

#### API for Rails

See [ruby-prof Rails](https://github.com/ruby-prof/ruby-prof#profiling-rails) for more info.

---
## Wall-Clock

This is an old example.  There are better ways than using a wall-clock approach.

```
Example

require 'spec_helper'
describe 'add collection to collection' do
  describe 'time for each approach' do
    it 'should perform consistently across each approach' do
      repetitions = 10
      results = [0,0,0]

      1.upto(repetitions) do |i|
        parent_collection1 = Hydra::PCDM::Collection.create
        parent_collection2 = Hydra::PCDM::Collection.create
        parent_collection3 = Hydra::PCDM::Collection.create
        child_collection1 = Hydra::PCDM::Collection.create
        child_collection2 = Hydra::PCDM::Collection.create
        child_collection3 = Hydra::PCDM::Collection.create

        st = Time.now.to_f
        parent_collection1.members << child_collection1
        t = Time.now.to_f - st
        results[0] += t

        st = Time.now.to_f
        parent_collection2.child_collections = [child_collection2]
        t = Time.now.to_f - st
        results[1] += t

        st = Time.now.to_f
        Hydra::PCDM::AddCollectionToCollection.call( parent_collection3, child_collection3 )
        t = Time.now.to_f - st
        results[2] += t
      end

      format = "%-20s   %11.8f   %14.8f\n"
      printf("\n\n")

      puts
      puts( "============================================" )
      puts( " Adding one collection to a collection (#{repetitions} repetitions)" )
      puts( "============================================" )
      puts( "    add approach       total time (s)   per object time (s)")
      puts( "--------------------   --------------   -------------------")

      printf( format,"members <<",  results[0], results[0]/repetitions )
      printf( format,"collections=",results[1], results[1]/repetitions )
      printf( format,"service call",results[2], results[2]/repetitions )    end
  end
end
```
