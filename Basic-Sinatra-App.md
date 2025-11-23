        ├─ app.rb
        ├─ config.ru
        └─ Gemfile

Demonstrates a *rackable* web application.

The Rudimentary branch shows a single-file application. Once an application grows in complexity, it will be preferable to separate code into maintainable files. In many scenarios, developers prefer having HTML in separate template files instead of embedded in a programming language's source code.

Additionally, Sinatra applications will need to be deployed to a web server for others to access. Using the Rackup gem with the Sinatra base class gives a web application a standardized entry point. 

'config.ru' is a Rack configuration file (ru stands for "rackup"). Rack provides a minimal interface between web servers that support Ruby and Ruby frameworks. It's like a Ruby implementation of a CGI which offers a standard protocol for web servers to execute programs.

Lastly, the Rudimentary USAGE file had the developer install the Ruby Gems into the global space. The developer and the hosting server have no knowledge of the Ruby Gem dependencies. Using Ruby's package manager, `Bundler`, a developer can install all of the application's dependencies. `Gemfile`


This is not desirable because the gem versions installed will vary overtime due to upgrades. This technique can introduce anomalies and breakages. 


`bundle install` will create a `Gemfile.lock` file. This will enforce the same version of each Ruby Gem in subsequent installations.

basic branch

TODO: Describe each file and why app.rb changed in Wiki.

