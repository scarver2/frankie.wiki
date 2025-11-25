*Frankie's Compendium of Sinatra Knowledge*

## Getting Started with Sinatra

* https://lortza.github.io/2024/10/27/sinatra-from-scratch-pt1.html
* https://lortza.github.io/2024/10/27/sinatra-from-scratch-pt2.html
* https://lortza.github.io/2024/12/10/sinatra-from-scratch-pt3.html
* [How to Build a Sinatra Web App](https://jcguest.github.io/how_to_build_a_sinatra_web_app)
* [Build a Sinatra MVC Framework](https://www.sitepoint.com/build-a-sinatra-mvc-framework/)
* [Explore Sinatra and its Potential for Building Performant Web Apps](https://medium.com/simform-engineering/explore-sinatra-and-its-potential-for-building-web-apps-8463a2db0a0b)
* [Setting the backstage: Rack and Sinatra](https://blog.codeminer42.com/setting-the-backstage-rack-and-sinatra/)
* https://nickcharlton.net/posts/structuring-sinatra-applications.html

## API
* [Creating an API with Sinatra: A Comprehensive Guide](https://www.linkedin.com/pulse/creating-api-sinatra-comprehensive-guide-germ%C3%A1n-silva-0ajxf/)

## App Generators
* [quik](https://github.com/quikstart/sinatra-starter-template)
* [snfn](https://github.com/zachpendleton/snfn)
* [Hazel](https://github.com/c7/hazel)
* [Corneal](https://github.com/thebrianemory/corneal)
* [blue-eyes](https://github.com/bennyfactor/blue-eyes)

## Asset Pipeline
### JavaScript
#### NodeJS
* [Importing a Node module into a Sinatra app](https://stackoverflow.com/questions/70518494/importing-a-node-module-into-a-sinatra-app)
* [Integrating Sinatra With Frontend Frameworks](https://peerdh.com/blogs/programming-insights/integrating-sinatra-with-frontend-frameworks)

#### React
* [How to set up a basic Sinatra + React webapp in 2025](https://gist.github.com/peterc/91d9bc6397eb93e65897c1826f35e345) <-Vite
* [React Sinatra Example](https://github.com/montalvomiguelo/react-sinatra-example/)
* [Sinatra with React and Webpack](https://github.com/QuickMonkeys/sinatra-react-webpack)

#### Vue
* [Sinatra with WebPack and Vue.js](https://github.com/Asuforce/sinatra_with_vue)
* [Vue/Sinatra boiler](https://github.com/MaxPleaner/vue-sinatra-boiler)
* [Sinatra Webpack Vue.js SPA Template Project](https://github.com/kopylovvlad/sinatra-webpack-vuejs-template)




silva-0ajxf/)


## CI/CD

Health Check Endpoint
```ruby
  get "/healthz" do
    status 200
    "OK"
  end
```

## Deployment & Hosting

### Capistrano
* https://www.babar.im/blog/sysadmin/how-to-deploy-sinatra-app-with-puma-and-nginx-manually-no-capistrano.html


### Docker
* https://github.com/craic/docker_sinatra_examples
* https://www.codewithjason.com/dockerize-sinatra-application/
* https://www.jdno.dev/dockerizing-sinatra/
* https://github.com/jdno/docker-sinatra-api
* [Configure Sinatra with NGINX and Passenger Fusion](https://medium.com/hackernoon/easily-deploy-your-sinatra-app-to-digitalocean-with-docker-293b71ea7350)

#### Kamal
* https://thelazybison.com/blog/automating-deployments-blog/

### VPS
#### AWS
#### S3
##### Lambdas
*Watch your expenditure. Ruby uses system resources and incurs startup time. You might consider another programming language for lamdas*
* https://github.com/aws-samples/serverless-sinatra-sample
* https://blog.eq8.eu/article/sinatra-on-aws-lambda.html

#### Digital Ocean

#### VULTR

## Exportable File Formats

```ruby
get '/.xml' do
  content_type 'application/xml'
  user.to_xml
end
```

* CSV
* JSON
* PDF
* XML
* YAML https://ssojet.com/serialize-and-deserialize/serialize-and-deserialize-yaml-in-sinatra/

## View Templates
* Arbre
* ERB
* HAML
* HTML
* Liquid
* MarkDown
* Mustache
* Slim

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

## Other Sinatra Boilerplates

* https://github.com/eltonsantos/basic-sinatra
* [activefx's sinatra-template](https://github.com/activefx/sinatra-template)
* https://github.com/danmayer/sinatra_template <-good api and web
* https://webflow.com/templates/html/sinatra-business-website-template
* and, [Frankie](https://github.com/scarver2/frankie), of course :)

## Sinatra Internals

### Override Sinatra Defaults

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
* [Testing Sinatra With Rack::Test](https://sinatrarb.com/testing.html)
