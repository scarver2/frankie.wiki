Additional reading on your quest for Sinatra knowledge.


## API


## CI/CD

Health Check Endpoint
```ruby
  get "/healthz" do
    status 200
    "ok"
  end
```
Kamal https://thelazybison.com/blog/automating-deployments-blog/

## Override Defaults

Change views location https://stackoverflow.com/a/69030126
```ruby
  configure do
    set :root,  File.dirname(__FILE__)
    set :views, Proc.new { File.join(root, 'app', 'views') }
  end
```


## Exportable File Formats

CSV
JSON
XML
YAML https://ssojet.com/serialize-and-deserialize/serialize-and-deserialize-yaml-in-sinatra/

