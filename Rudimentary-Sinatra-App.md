# Rudimentary Sinatra App

        └─ app.rb

This app demonstrates the least amount of coding for an operational Sinatra web application in a single-file with four lines of code.

[USAGE.md](https://github.com/scarver2/frankie/blob/rudimentary/USAGE.md)

## How it Works

```ruby
require 'sinatra'
```

These three lines of code tell Sinatra to watch for an HTTP GET request in the root and return text to requestor.
```ruby
get '/' do
  'Hello World'
end
```

## Note to Sinatra and Ruby NOOBs

The source code in this branch is a good entryway to web development with Ruby. Seasoned Rubyists will add a string literal and a shell execution header, plus a Gemfile, a process runner, a linter, and a test suite. Review Frankie's other branches for more linguistic-styling, complexity, and robustness.