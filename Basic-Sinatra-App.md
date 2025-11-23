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

## Rack

Eventually, Sinatra applications will need to be deployed to a web server for others to access. Using the Rackup gem with the Sinatra base class gives a web application a standardized entry point. 

`config.ru` is a Rack configuration file (ru stands for "rackup"). Rack provides a minimal interface between web servers that support Ruby and Ruby frameworks. It's like a Ruby implementation of a CGI which offers a standard protocol for web servers to execute programs.

## Bundling Ruby Gems

The Rudimentary USAGE file had the developer manually install the Ruby Gems into the global gemset. The developer and the hosting server have no knowledge of the Ruby Gem dependencies. Using Ruby's package manager, `Bundler`, a developer can install all of the application's dependencies. `Gemfile`

This is not desirable because the gem versions installed will vary overtime due to upgrades. This technique can introduce anomalies and breakages. 

`bundle install` will create a `Gemfile.lock` file. This will enforce the same version of each Ruby Gem in subsequent installations.

basic branch

TODO: Describe each file and why app.rb changed in Wiki.

