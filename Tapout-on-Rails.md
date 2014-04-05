# Tapout on Rails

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
