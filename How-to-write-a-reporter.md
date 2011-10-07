# How To Write a Reporter

Writing a reporter is fairly straight forward. You are basically writing a listener class, base on an abstract base class that acts a kind of interface class to help you construct a reporter with some basic defaults and helper methods. It's a good idea to look at that code to get an idea of what you will be creating on top of it.

  http://github.com/rubyworks/tapout/blob/master/lib/tapout/reporters/abstract.rb

Okay, so now lets start out by creating an empty subclass.

```ruby
  require 'tapout/reporters/abstract'
  module TapOut
    module Reporters

      # My cool new TapOut reporter.
      class MyReporter < Abstract
        ...
      end

    end
  end
```

More coming soon...
