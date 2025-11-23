*refer to [Rudimentary-Sinatra-App](https://github.com/scarver2/frankie/wiki/Rudimentary-Sinatra-App) for full documentation*

## Explanation of Source Code

Line 4 implements Ruby's built-in templating language [ERB](https://github.com/ruby/erb). The output of the ```erb``` method will be sent to the browser.

```ruby
get '/' do
  erb :index
end
```

Line 7 tells the Ruby compiler this is the end of executable code. Any information in the file after this directive should be considered a ```DATA``` block.

```ruby
__END__
```

Lines 9 through 20 leverage Ruby's ```DATA``` block feature coupled with Sinatra's syntactic naming. 

Line 11 ```@@ layout``` tells Sinatra to use this section of text as the HTML wrapper for any HTTP responses. 

Line 16 ```<%= yield %>``` tells the ERB templating engine to insert the output from the ```get "/"``` here. It literally hands-off (aka yields) output to that method (aka block).

Line 19 ```@@ index``` is an arbitrary name. Frankie uses ```index``` to by convention. By default, most web servers return the index file in the root directory when no file is specified on an ```HTTP GET``` request.

```ruby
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

## Additional Reading


Examine the [Sinatra's Inline Templating methods](https://github.com/sinatra/sinatra/blob/main/lib/sinatra/base.rb#L1426) to see how Sinatra parses the ```DATA``` block.

```ruby
def template(name, &block)
...
def layout(name = :layout, &block)
...
def inline_templates=(file = nil)
...
```

Honeybadger has an excellent explanation of 
[Mixing code and data in Ruby with DATA and __END__](https://www.honeybadger.io/blog/data-and-end-in-ruby/).
