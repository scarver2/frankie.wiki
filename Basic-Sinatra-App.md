        ├─ views
          ├─ index.html.erb
          └─ layout.html.erb
        ├─ app.rb
        ├─ config.ru
        └─ Gemfile

Demonstrates a modular *rackable* web application.

The [Rudimentary branch](https://github.com/scarver2/frankie/tree/rudimentary-template) shows a single-file, templated web application. Once an application grows in complexity, it will be preferable to separate code into smaller, maintainable files with a single responsibility. In many scenarios, developers prefer having HTML in separate template files instead of embedded in a programming language's source code.

## HTML Templates

Sinatra will attempt to load templates from the `views` folder in the same directory as the application file.

```ruby

__END__

@@ layout
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>Sinatra sings</title>
  </head>
  <body><%= yield %></body>
</html>

@@ index
<h1>Hello World</h1>
```

For starters, let's move the HTML from [Rudimentary's `DATA` block](https://github.com/scarver2/frankie/blob/rudimentary-template/app.rb#L9-L20) into separate HTML files. These are templated files with embedded Ruby code so the files will need to be saved with the appropriate extensions. Ruby naming conventions start with a descriptive filename, a filename extension of the target filetype after templating is applied, and then a trailing extension defining the templating language. 

```ruby
  get '/' do
    erb :index
  end
```

In this case, our Sinatra app invokes the ERB template with the filename of `index` with the anticipated return of HTML, or simply   `index.html.erb`. Move the contents of the `@@ index` to `views/index.html.erb`.

Developers prefer to include their common page HTML markup like headers, footers, and styling in a separate layout file. Sinatra respects this convention, by loading a `layout.html.erb` first, if present. Move the contents of Rudimentary's inline layout to `views/layout.html.erb`.

The `__END__`, `@@ layout`, and `@@ index` can be removed from the app code.

## Rackup

Eventually, Sinatra applications will need to be deployed to a web server for others to access. Using the [Rackup](https://github.com/rack/rackup) gem with the Sinatra base class gives a web application a standardized entry point. 

`config.ru` is a Rack configuration file. The `.ru` extension stands for *rackup*. It is a standard Ruby file with a single purpose of bootstrapping our web application. `bundle exec rackup` will execute the configuration file.

Basic branch requires a change to the `app.rb` file. Since the bootstrap code is moved to `config.ru`, Frankie needs to expose Sinatra's DSL to Rack. Two changes are needed to adapt to the new environment. 

1) Remove the `require 'sinatra'` include.
2) Wrap the app code with Sinatra's base class.

```ruby
class App < Sinatra::Base
  get '/' do
    erb :index
  end
end
```

Since `config.ru` is a bootstrap, it seems like a good place to make Frankie aware of Sinatra. We also need to tell Frankie where to find the web application source code using a `require_relative`, meaning *relative* to the file location of `config.ru`. Lastly, we tell Rack to point traffic to the entry point class called `App`. 

```ruby
require 'sinatra/base'
require_relative 'app'

run App
```

## Bundling Ruby Gems

The Rudimentary USAGE file had the developer manually install the Ruby Gems into the global gemset. The developer and the hosting server have no knowledge of the Ruby Gem dependencies. This is not desirable because the gem versions installed will vary overtime due to upgrades. This technique can introduce anomalies and breakages. 

Using Ruby's package manager, `Bundler`, a developer can install all of the application's dependencies consistently using the same version. Instead of installing gems manually from the shell, Basic branch moves this to a`Gemfile`. The `Gemfile` also tells `Bundler` where to find the Ruby gems.

```ruby
source 'https://rubygems.org'

gem 'puma'
gem 'rackup'
gem 'sinatra'
```

`bundle install` will create a `Gemfile.lock` file that specifies the specific version of each gem used by the Ruby application. This will enforce the same version of each Ruby Gem in subsequent installations.

## Start the Rack Server

```bash
bundle exec rackup
```

The Rack application will start.

```bash
Puma starting in single mode...
* Puma version: 7.0.4 ("Romantic Warrior")
* Ruby version: ruby 3.4.4 (2025-05-14 revision a38531fd3f) +PRISM [x86_64-darwin24]
*  Min threads: 0
*  Max threads: 5
*  Environment: development
*          PID: 6640
* Listening on http://127.0.0.1:9292
* Listening on http://[::1]:9292
Use Ctrl-C to stop
```

Visit `http://localhost:9292` to confirm "Hello World" still appears.

Congratulations! Frankie is now officially a Rack-based application.

## Developer Notes & Further Reading

In your research of Sinatra, you will find multiple of variations of `config.ru` and `app.rb`. The techniques in this repo are designed for consistency throughout the successive branches. It would be acceptable to include the `require: 'sinatra/base'` in the `app.rb` file so it's clear what the Sinatra dependency is.

There are many Sinatra applications operating today with just this code alone. Successive branches of this will demonstrate website and API. The Advanced branches will demonstrate scalable Sinatra websites and microservices.

[The Rack repo](https://github.com/rack/rack)
Stack Overflow has good commentary [What is this file config.ru, and what is it for?](https://stackoverflow.com/questions/55072891/what-is-this-file-config-ru-and-what-is-it-for
Heroku has an article for [Deploying Rack-based Apps](https://devcenter.heroku.com/articles/rack)