# Quick Start Guide

*For Minitest 4 please see [[Quick Start with Minitest 4]].*

If you are currently using Minitest, the test framework that ships with Ruby, then you are in luck.
Getting started is easy as pie. 

First, install the Minitest TAP-Y/J plugin, [Minitap](https://github.com/rubyworks/minitap). This will install [minitap](https://rubygems.org/gems/minitap), [tapout](https://rubygems.org/gems/tapout), [ansi](https://rubygems.org/gems/ansi) and [json](https://rubygems.org/gems/json) gems.

    $ gem install minitap

Or, of course, add it to your Gemfile.

    gem "minitap", "~> 0.5"

Then run your tests with the `--tapy` or `--tapj` option.

    $ ruby -Ilib test/runner.rb - --tapy

Now the fun part. To get any one of the cool tapout report formats, simply pipe the output to the `tapout` command line tool with the report format name as an argument.

    $ ruby test/example_test.rb - --tapy | tapout progress

If you don't supply a report format name, the traditional `dot` reporter will be used.
Use `tapout --help` to get a list of available report formats.


## For Minitest 4 or Older

First, install the Minitest TAP-Y/J plugin, [Minitap](https://github.com/rubyworks/minitap). This will install [minitap](https://rubygems.org/gems/minitap), [tapout](https://rubygems.org/gems/tapout), [ansi](https://rubygems.org/gems/ansi) and [json](https://rubygems.org/gems/json) gems.


    $ gem install minitap -v 0.4.1

Or, of course, add it to your Gemfile.

    gem "minitap", "~> 0.4"

Second, add this bit of code to your test helper script:

```ruby
    require 'minitap'
    MiniTest::Unit.runner = MiniTest::TapY.new
```

Now when you run your tests, TAP-Y will be the output. If you want to make the output selectable, one way to do it is to wrap the above in an environment variable condition, e.g.

```ruby
    if ENV['rpt'] != 'default'
      require 'minitap'
      MiniTest::Unit.runner = MiniTest::TapY.new
    end
```

Now the fun part. To get any one of the cool tapout report formats, simply pipe the output to the `tapout` command line tool with the report format name as an argument.

    $ ruby test/example_test.rb | tapout progress

If you don't supply a report format name, the traditional `dot` reporter will be used.
Use `tapout --help` to get a list of available report formats.


## Using Minitap with Rake

You can use `tapout` with Rake's test task as well, just be sure to use the `-q` option to remove extraneous output.

    $ rake -q test | tapout

Of course you probably want to pass the output to tapout automatically. Thankfully Rake's test task allows us to append to the command that runs the test using `TESTOPTS` environment variable.

    $ TESTOPTS="| tapout" rake -q test

Or in the task's definition itself using the `options` setting:

```ruby
    Rake::TestTask.new do |t|
      t.libs << "test"
      t.test_files = FileList['test/test*.rb']
      t.verbose = false
      t.options = "| tapout"
    end
```