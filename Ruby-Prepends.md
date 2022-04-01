## Prepend Class and Instance Methods

The examples here show how to prepend `/app/controllers/my_app/collection_controller.rb`

### Setup that is the same for both

* edit config/application.rb
```
config.to_prepare do
  # for each prepended class
  # OriginalApp::OriginalClassName.prepend PrependedModuleName::OriginalClassName
  Spotlight::ReindexJob.prepend PrependedJobs::ReindexJob
end
```

* create directory app/prepends/prepended_jobs
* create file to do the prepends (e.g. app/prepends/prepended_jobs/reindex_job.rb)
```
# Based on the Module#prepend pattern in ruby.
# Uses the to_prepare Rails hook in application.rb to inject this module to override Spotlight::ReindexJob module
module PrependedJobs::ReindexJob


end
```

### Example prepended instance method
```
module PrependedJobs::ReindexJob
  # override show method (example)
  def show
    # Your replacement show method.
  end
end
```
 

### Example prepended class method
```
module PrependedJobs::ReindexJob
  module ClassMethods # use this line verbatim
    # override required_terms method (example)
    def required_terms
      # Your replacement required_terms method.
    end
  end

  # Use this part verbatim
  def self.prepended(base)
    class << base
      prepend ClassMethods
    end
  end
end
```
