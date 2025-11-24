Additional reading on your quest for Sinatra knowledge.


## API

## Hosting

### AWS

#### Lambdas
*Watch your expenditure. Ruby uses system resources and incurs startup time. You might consider another programming language for lamdas*
* https://github.com/aws-samples/serverless-sinatra-sample
* https://blog.eq8.eu/article/sinatra-on-aws-lambda.html

### Digital Ocean

### VULTR

## CI/CD

Health Check Endpoint
```ruby
  get "/healthz" do
    status 200
    "OK"
  end
```
Kamal https://thelazybison.com/blog/automating-deployments-blog/

## Exportable File Formats

```ruby
get '/.xml' do
  content_type 'application/xml'
  user.to_xml
end
```

* CSV
* JSON
* XML
* YAML https://ssojet.com/serialize-and-deserialize/serialize-and-deserialize-yaml-in-sinatra/

## Gemfile 

Prior to `rubygems` version 2.4.19
```ruby
ruby File.read(".ruby-version").strip
```

After `rubygems` version 2.4.19
```ruby
ruby file: ".ruby-version"
```
https://andycroll.com/ruby/read-ruby-version-in-your-gemfile/

## Sinatra Beginner

* https://lortza.github.io/2024/10/27/sinatra-from-scratch-pt1.html
* https://lortza.github.io/2024/10/27/sinatra-from-scratch-pt2.html
* https://lortza.github.io/2024/12/10/sinatra-from-scratch-pt3.html
* and, [Frankie](https://github.com/scarver2/frankie), of course :)

## Sinatra Other Boilerplates

* https://github.com/eltonsantos/basic-sinatra

## Sinatra Internals

### Override Defaults

* Change `public` folder location https://stackoverflow.com/questions/2437390/serving-static-files-with-sinatra
  alternatively use Rack::Static https://stackoverflow.com/a/52511625/307308
* Change `views` folder location https://stackoverflow.com/a/69030126

```ruby
  configure do
    set :root, File.dirname(__FILE__)
    set :public_folder, Proc.new { File.join(root, 'public') }
    set :views, Proc.new { File.join(root, 'app', 'views') }
  end
```

## Testing

* Cucumber https://larry-price.com/blog/2013/01/19/testing-a-sinatra-app-with-capybara/
* Capybara https://www.zilverline.com/blog/end-to-end-tests-ruby-using-sinatra-rspec-capybara-selenium
* Faker https://gist.github.com/juliocesar/639636
* JavaScript https://larry-price.com/blog/2014/08/05/javascript-testing-with-capybara-and-cucumber/
* MiniTest http://blog.simontaranto.com/post/2013-10-18-testing-sinatra-apps-with-capybara-and-minitest.html/
* RSpec https://backend.turing.edu/module2/lessons/feature_testing_in_rspec_for_a_sinatra_app
