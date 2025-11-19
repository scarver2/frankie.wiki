# Rudimentary Sinatra App

        └─ app.rb

This single source file demonstrates the least amount of coding needed for an operational Sinatra web application with only four lines of code.

## Documentation of Usage
View [Frankie's Rudimentary USAGE](https://github.com/scarver2/frankie/blob/rudimentary/USAGE.md) file for instructions.

## Explanation of Source Code

This line will include Sinatra's <abbr title="Domain-Specific Language">DSL</abbr> . It exposes methods documented in [Sinatra's Base Class API](https://rubydoc.info/gems/sinatra/Sinatra/Base).
```ruby
require 'sinatra'
```

In these three lines of code, we will leverage [Sinatra's GET method](https://rubydoc.info/gems/sinatra/Sinatra/Base#get-class_method)    to watch for an HTTP GET request and return text to requestor.
```ruby
get '/' do
  'Hello World'
end
```

## Note to Newcomers to Sinatra and/or Ruby

The source code in this branch is a good entryway to web development with Ruby. Seasoned Rubyists will add a string literal and a shell execution header, plus a Gemfile, a process runner, a linter, and a test suite. Review [Frankie's other branches](https://github.com/scarver2/frankie/branches) for more linguistic-styling, complexity, and robustness.
