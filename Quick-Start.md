# Quick Start Guide

## With Minitest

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


## With Rake

You can use `tapout` with Rake's test task, you need to instruct Rake to use TAP-Y/J output. This can be done with the `TESTOPTS` environment variable. Also you need to make sure that Rake suppresses all extraneous output. This can be done with the `-q` flag.

    $ TESTOPTS="- --tapy" rake -q test

Most likely you want to pass the output to tapout automatically. Thankfully Rake's test task allows us to append a piped command to the `TESTOPTS` environment variable.

    $ TESTOPTS="- --tapy | tapout" rake -q test

Of course, who wants to type this all the time. Instead we can modify the options in the Rakefile:

```ruby
  Rake::TestTask.new do |t|
    t.libs << "lib"
    t.libs << "test"
    t.test_files = FileList['test/test*.rb']
    t.verbose = false
    t.options = "- --tapy | tapout"
  end
```

The `verbose` property serves the same purpose as `-q` on the command line and the `options` property is the same as the `TESTOPTS` environment variable. In order to adjust the tapout format you could use a `ENV['rpt']`, e.g.

```ruby
    t.options = "- --tapy | tapout #{ENV['rpt']}"
```

Then on the command line:

    $ rpt=progress rake test

There's probably a number of ways to approach this problem. If you have any alternative suggestions, please let us know!


## Tapout on Rails

Rails provides a set of Rake tasks for testing. While `Rails::TestTask` is a subclass on `Rake::TestTask`, it does not shell-out for testing like the Rake test task can, therefore adding a pipe to `TESTOPTS` will not work.

One work around for this, offered up by @abinoam, is to shell-out the Rails Rake task.

```ruby
desc "Run 'rake test' through tapout"
task :tapout, [:reporter] do |t, args|
  reporter = args.reporter || "runtime"
  sh "RAILS_ENV='test' TESTOPTS='- --tapy' bin/rake -q test | tapout #{reporter}"
end
```

With this one can run `rake tapout` or even `rake tapout[outline]` to select the output reporter.
