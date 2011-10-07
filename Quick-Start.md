# Quick Start Guide

If you are currently using MiniTest, the test framework that ships with Ruby, then you are in luck.
Getting started is easy a pie.

First, install the MiniTest TAP-Y/J plugin, `minitap`.

    $ gem install minitap

This will install `minitap`, `tapout`, `ansi` and `json` gems.

Second add this bit of code to your test helper script:

```ruby
    require 'minitap'
    MiniTest::Unit.runner = MiniTest::TapY.new
```

Now when you run your tests, TAP-Y will be the output. If you want to make the output selectable one way to do is it wrap the above in an environment variable condition, e.g.

```ruby
    if ENV['rpt'] != 'default'
      require 'minitap'
      MiniTest::Unit.runner = MiniTest::TapY.new
    end
```

Now the fun part. To get anyone of the cool tapout report formats, simply pipe the output to the tapout command line tool with the report format name as an argument.

    $ rake -s test | tapout progressbar

If you don't supply a report format name, the traditional `dotprogress` reporter will be used.
Use `tapout --help` to get a list of available report formats.
