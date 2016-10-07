# 2.1 #
### rails newコマンド ###

```
ejima_kazunori:~/workspace/hello_app (master) $ cd ../
ejima_kazunori:~/workspace $ ls -la
total 20
drwxrwxr-x  4 ubuntu ubuntu 4096 Sep  8 07:47 ./
drwxr-xr-x 23 ubuntu ubuntu 4096 Sep 28 06:39 ../
drwxr-xr-x  3 ubuntu ubuntu 4096 Sep  8 06:50 .c9/
-rw-rw-r--  1 ubuntu ubuntu  948 Aug 11 11:22 README.md
drwxr-xr-x 14 ubuntu ubuntu 4096 Sep 28 05:07 hello_app/
ejima_kazunori:~/workspace $ rails _4.2.2_ new toy_app
      create  
      create  README.rdoc
      create  Rakefile
      create  config.ru
      create  .gitignore
      create  Gemfile
      create  app
      create  app/assets/javascripts/application.js
      create  app/assets/stylesheets/application.css
      create  app/controllers/application_controller.rb
      create  app/helpers/application_helper.rb
      create  app/views/layouts/application.html.erb
      create  app/assets/images/.keep
      create  app/mailers/.keep
      create  app/models/.keep
      create  app/controllers/concerns/.keep
      create  app/models/concerns/.keep
      create  bin
      create  bin/bundle
      create  bin/rails
      create  bin/rake
      create  bin/setup
      create  config
      create  config/routes.rb
      create  config/application.rb
      create  config/environment.rb
      create  config/secrets.yml
      create  config/environments
      create  config/environments/development.rb
      create  config/environments/production.rb
      create  config/environments/test.rb
      create  config/initializers
      create  config/initializers/assets.rb
      create  config/initializers/backtrace_silencers.rb
      create  config/initializers/cookies_serializer.rb
      create  config/initializers/filter_parameter_logging.rb
      create  config/initializers/inflections.rb
      create  config/initializers/mime_types.rb
      create  config/initializers/session_store.rb
      create  config/initializers/wrap_parameters.rb
      create  config/locales
      create  config/locales/en.yml
      create  config/boot.rb
      create  config/database.yml
      create  db
      create  db/seeds.rb
      create  lib
      create  lib/tasks
      create  lib/tasks/.keep
      create  lib/assets
      create  lib/assets/.keep
      create  log
      create  log/.keep
      create  public
      create  public/404.html
      create  public/422.html
      create  public/500.html
      create  public/favicon.ico
      create  public/robots.txt
      create  test/fixtures
      create  test/fixtures/.keep
      create  test/controllers
      create  test/controllers/.keep
      create  test/mailers
      create  test/mailers/.keep
      create  test/models
      create  test/models/.keep
      create  test/helpers
      create  test/helpers/.keep
      create  test/integration
      create  test/integration/.keep
      create  test/test_helper.rb
      create  tmp/cache
      create  tmp/cache/assets
      create  vendor/assets/javascripts
      create  vendor/assets/javascripts/.keep
      create  vendor/assets/stylesheets
      create  vendor/assets/stylesheets/.keep
         run  bundle install
Fetching gem metadata from https://rubygems.org/
Fetching version metadata from https://rubygems.org/
Fetching dependency metadata from https://rubygems.org/
Resolving dependencies.......................................................................................
Installing rake 11.3.0
Using i18n 0.7.0
Using json 1.8.3
Installing minitest 5.9.1
Using thread_safe 0.3.5
Using builder 3.2.2
Using erubis 2.7.0
Using mini_portile2 2.1.0
Using pkg-config 1.1.7
Using rack 1.6.4
Using mime-types-data 3.2016.0521
Using arel 6.0.3
Using debug_inspector 0.0.2
Using bundler 1.12.5
Using byebug 9.0.5
Using coffee-script-source 1.10.0
Using execjs 2.7.0
Using thor 0.19.1
Using concurrent-ruby 1.0.2
Using multi_json 1.12.1
Using sass 3.4.22
Using tilt 2.0.5
Using spring 1.7.2
Using sqlite3 1.3.11
Using turbolinks-source 5.0.0
Using rdoc 4.2.2
Using tzinfo 1.2.2
Using nokogiri 1.6.8
Using rack-test 0.6.3
Using mime-types 3.1
Using binding_of_caller 0.7.2
Using coffee-script 2.4.1
Using uglifier 3.0.2
Using sprockets 3.7.0
Using turbolinks 5.0.1
Using sdoc 0.4.1
Using activesupport 4.2.2
Using loofah 2.0.3
Using mail 2.6.4
Using rails-deprecated_sanitizer 1.0.3
Using globalid 0.3.7
Using activemodel 4.2.2
Using jbuilder 2.6.0
Using rails-html-sanitizer 1.0.3
Using rails-dom-testing 1.0.7
Using activejob 4.2.2
Using activerecord 4.2.2
Using actionview 4.2.2
Using actionpack 4.2.2
Using actionmailer 4.2.2
Using railties 4.2.2
Using sprockets-rails 3.2.0
Using coffee-rails 4.1.1
Using jquery-rails 4.2.1
Using rails 4.2.2
Using sass-rails 5.0.6
Using web-console 2.3.0
Bundle complete! 12 Gemfile dependencies, 57 gems now installed.
Use `bundle show [gemname]` to see where a bundled gem is installed.
         run  bundle exec spring binstub --all
* bin/rake: spring inserted
* bin/rails: spring inserted
ejima_kazunori:~/workspace $ cd toy_app
ejima_kazunori:~/workspace/toy_app $ bundle install --without production
Fetching gem metadata from https://rubygems.org/
Fetching version metadata from https://rubygems.org/
Fetching dependency metadata from https://rubygems.org/
Resolving dependencies............
Using rake 11.3.0
Using i18n 0.7.0
Using json 1.8.3
Using minitest 5.9.1
Using thread_safe 0.3.5
Using builder 3.2.2
Using erubis 2.7.0
Using mini_portile2 2.1.0
Using pkg-config 1.1.7
Using rack 1.6.4
Using mime-types-data 3.2016.0521
Using arel 6.0.3
Using debug_inspector 0.0.2
Using bundler 1.12.5
Using columnize 0.9.0
Using debugger-linecache 1.2.0
Using slop 3.6.0
Using coffee-script-source 1.10.0
Using execjs 2.7.0
Using thor 0.19.1
Using concurrent-ruby 1.0.2
Using multi_json 1.12.1
Using sass 3.4.22
Using tilt 1.4.1 (was 2.0.5)
Using spring 1.1.3 (was 1.7.2)
Using sqlite3 1.3.9 (was 1.3.11)
Using rdoc 4.2.2
Using tzinfo 1.2.2
Using nokogiri 1.6.8
Using rack-test 0.6.3
Using mime-types 3.1
Using binding_of_caller 0.7.3.pre1 (was 0.7.2)
Using byebug 3.4.0 (was 9.0.5)
Using coffee-script 2.4.1
Using uglifier 2.5.3 (was 3.0.2)
Using sprockets 3.7.0
Using sdoc 0.4.0 (was 0.4.1)
Using activesupport 4.2.2
Using loofah 2.0.3
Using mail 2.6.4
Using rails-deprecated_sanitizer 1.0.3
Using globalid 0.3.7
Using activemodel 4.2.2
Using jbuilder 2.2.3 (was 2.6.0)
Using rails-html-sanitizer 1.0.3
Using rails-dom-testing 1.0.7
Using activejob 4.2.2
Using activerecord 4.2.2
Using actionview 4.2.2
Using actionpack 4.2.2
Using actionmailer 4.2.2
Using railties 4.2.2
Using sprockets-rails 3.2.0
Using coffee-rails 4.1.0 (was 4.1.1)
Using jquery-rails 4.0.3 (was 4.2.1)
Using rails 4.2.2
Using sass-rails 5.0.2 (was 5.0.6)
Using web-console 2.0.0.beta3 (was 2.3.0)
Using turbolinks 2.3.0 (was 5.0.1)
Bundle complete! 14 Gemfile dependencies, 59 gems now installed.
Gems in the group production were not installed.
Use `bundle show [gemname]` to see where a bundled gem is installed.
ejima_kazunori:~/workspace/toy_app $ git init
Initialized empty Git repository in /home/ubuntu/workspace/toy_app/.git/
ejima_kazunori:~/workspace/toy_app (master) $ git add -A
ejima_kazunori:~/workspace/toy_app (master) $ git commit -m "Initialize repository"
[master (root-commit) 49c5232] Initialize repository
 57 files changed, 1005 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 Gemfile
 create mode 100644 Gemfile.lock
 create mode 100644 README.rdoc
 create mode 100644 Rakefile
 create mode 100644 app/assets/images/.keep
 create mode 100644 app/assets/javascripts/application.js
 create mode 100644 app/assets/stylesheets/application.css
 create mode 100644 app/controllers/application_controller.rb
 create mode 100644 app/controllers/concerns/.keep
 create mode 100644 app/helpers/application_helper.rb
 create mode 100644 app/mailers/.keep
 create mode 100644 app/models/.keep
 create mode 100644 app/models/concerns/.keep
 create mode 100644 app/views/layouts/application.html.erb
 create mode 100755 bin/bundle
 create mode 100755 bin/rails
 create mode 100755 bin/rake
 create mode 100755 bin/setup
 create mode 100755 bin/spring
 create mode 100644 config.ru
 create mode 100644 config/application.rb
 create mode 100644 config/boot.rb
 create mode 100644 config/database.yml
 create mode 100644 config/environment.rb
 create mode 100644 config/environments/development.rb
 create mode 100644 config/environments/production.rb
 create mode 100644 config/environments/test.rb
 create mode 100644 config/initializers/assets.rb
 create mode 100644 config/initializers/backtrace_silencers.rb
 create mode 100644 config/initializers/cookies_serializer.rb
 create mode 100644 config/initializers/filter_parameter_logging.rb
 create mode 100644 config/initializers/inflections.rb
 create mode 100644 config/initializers/mime_types.rb
 create mode 100644 config/initializers/session_store.rb
 create mode 100644 config/initializers/wrap_parameters.rb
 create mode 100644 config/locales/en.yml
 create mode 100644 config/routes.rb
 create mode 100644 config/secrets.yml
 create mode 100644 db/seeds.rb
 create mode 100644 lib/assets/.keep
 create mode 100644 lib/tasks/.keep
 create mode 100644 log/.keep
 create mode 100644 public/404.html
 create mode 100644 public/422.html
 create mode 100644 public/500.html
 create mode 100644 public/favicon.ico
 create mode 100644 public/robots.txt
 create mode 100644 test/controllers/.keep
 create mode 100644 test/fixtures/.keep
 create mode 100644 test/helpers/.keep
 create mode 100644 test/integration/.keep
 create mode 100644 test/mailers/.keep
 create mode 100644 test/models/.keep
 create mode 100644 test/test_helper.rb
 create mode 100644 vendor/assets/javascripts/.keep
 create mode 100644 vendor/assets/stylesheets/.keep
ejima_kazunori:~/workspace/toy_app (master) $ git remote add origin https://github.com/EjimaKazunori/toy_app.git
ejima_kazunori:~/workspace/toy_app (master) $ git push -u origin master
Username for 'https://github.com': EjimaKazunori
Password for 'https://EjimaKazunori@github.com': 
Counting objects: 64, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (53/53), done.
Writing objects: 100% (64/64), 16.78 KiB | 0 bytes/s, done.
Total 64 (delta 2), reused 0 (delta 0)
remote: Resolving deltas: 100% (2/2), done.
To https://github.com/EjimaKazunori/toy_app.git
 * [new branch]      master -> master
Branch master set up to track remote branch master from origin.
ejima_kazunori:~/workspace/toy_app (master) $ git commit -am "Add hello"
[master bdae409] Add hello
 2 files changed, 6 insertions(+), 2 deletions(-)
ejima_kazunori:~/workspace/toy_app (master) $ heroku create
Creating app... done, ⬢ salty-crag-54097
https://salty-crag-54097.herokuapp.com/ | https://git.heroku.com/salty-crag-54097.git
ejima_kazunori:~/workspace/toy_app (master) $ git push heroku master
Counting objects: 71, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (60/60), done.
Writing objects: 100% (71/71), 17.29 KiB | 0 bytes/s, done.
Total 71 (delta 7), reused 0 (delta 0)
remote: Compressing source files... done.
remote: Building source:
remote: 
remote: -----> Ruby app detected
remote: -----> Compiling Ruby/Rails
remote: -----> Using Ruby version: ruby-2.2.4
remote: -----> Installing dependencies using bundler 1.11.2
remote:        Running: bundle install --without development:test --path vendor/bundle --binstubs vendor/bundle/bin -j4 --deployment
remote:        Warning: the running version of Bundler is older than the version that created the lockfile. We suggest you upgrade to the latest version of Bundler by running `gem install bundler`.
remote:        Fetching gem metadata from https://rubygems.org/...........
remote:        Fetching version metadata from https://rubygems.org/...
remote:        Fetching dependency metadata from https://rubygems.org/..
remote:        Installing i18n 0.7.0
remote:        Installing rake 11.3.0
remote:        Installing json 1.8.3 with native extensions
remote:        Installing minitest 5.9.1
remote:        Installing thread_safe 0.3.5
remote:        Installing builder 3.2.2
remote:        Installing erubis 2.7.0
remote:        Installing mini_portile2 2.1.0
remote:        Installing pkg-config 1.1.7
remote:        Installing rack 1.6.4
remote:        Installing mime-types-data 3.2016.0521
remote:        Installing arel 6.0.3
remote:        Installing coffee-script-source 1.10.0
remote:        Installing execjs 2.7.0
remote:        Installing thor 0.19.1
remote:        Installing concurrent-ruby 1.0.2
remote:        Installing multi_json 1.12.1
remote:        Using bundler 1.11.2
remote:        Installing rails_stdout_logging 0.0.5
remote:        Installing pg 0.17.1 with native extensions
remote:        Installing rails_serve_static_assets 0.0.5
remote:        Installing sass 3.4.22
remote:        Installing tilt 1.4.1
remote:        Installing tzinfo 1.2.2
remote:        Installing nokogiri 1.6.8 with native extensions
remote:        Installing rack-test 0.6.3
remote:        Installing mime-types 3.1
remote:        Installing rdoc 4.2.2
remote:        Installing coffee-script 2.4.1
remote:        Installing uglifier 2.5.3
remote:        Installing sprockets 3.7.0
remote:        Installing rails_12factor 0.0.2
remote:        Installing activesupport 4.2.2
remote:        Installing mail 2.6.4
remote:        Installing sdoc 0.4.0
remote:        Installing rails-deprecated_sanitizer 1.0.3
remote:        Installing globalid 0.3.7
remote:        Installing activemodel 4.2.2
remote:        Installing jbuilder 2.2.3
remote:        Installing activejob 4.2.2
remote:        Installing activerecord 4.2.2
remote:        Installing rails-dom-testing 1.0.7
remote:        Installing loofah 2.0.3
remote:        Installing rails-html-sanitizer 1.0.3
remote:        Installing actionview 4.2.2
remote:        Installing actionpack 4.2.2
remote:        Installing railties 4.2.2
remote:        Installing actionmailer 4.2.2
remote:        Installing sprockets-rails 3.2.0
remote:        Installing coffee-rails 4.1.0
remote:        Installing jquery-rails 4.0.3
remote:        Installing rails 4.2.2
remote:        Installing sass-rails 5.0.2
remote:        Installing turbolinks 2.3.0
remote:        Bundle complete! 14 Gemfile dependencies, 54 gems now installed.
remote:        Gems in the groups development and test were not installed.
remote:        Bundled gems are installed into ./vendor/bundle.
remote:        Post-install message from rdoc:
remote:        Depending on your version of ruby, you may need to install ruby rdoc/ri data:
remote:        <= 1.8.6 : unsupported
remote:        = 1.8.7 : gem install rdoc-data; rdoc-data --install
remote:        = 1.9.1 : gem install rdoc-data; rdoc-data --install
remote:        >= 1.9.2 : nothing to do! Yay!
remote:        Bundle completed (24.39s)
remote:        Cleaning up the bundler cache.
remote: -----> Preparing app for Rails asset pipeline
remote:        Running: rake assets:precompile
remote:        DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
remote:        Please register a mime type using `register_mime_type` then
remote:        use `register_compressor` or `register_transformer`.
remote:        https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
remote:        (called from block (2 levels) in <class:Railtie> at /tmp/build_1d54ec012e4f364c02d3ecd401b5a13a/vendor/bundle/ruby/2.2.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:57)
remote:        DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
remote:        Please register a mime type using `register_mime_type` then
remote:        use `register_compressor` or `register_transformer`.
remote:        https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
remote:        (called from block (2 levels) in <class:Railtie> at /tmp/build_1d54ec012e4f364c02d3ecd401b5a13a/vendor/bundle/ruby/2.2.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:58)
remote:        DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
remote:        Please register a mime type using `register_mime_type` then
remote:        use `register_compressor` or `register_transformer`.
remote:        https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
remote:        (called from block (2 levels) in <class:Railtie> at /tmp/build_1d54ec012e4f364c02d3ecd401b5a13a/vendor/bundle/ruby/2.2.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:57)
remote:        DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
remote:        Please register a mime type using `register_mime_type` then
remote:        use `register_compressor` or `register_transformer`.
remote:        https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
remote:        (called from block (2 levels) in <class:Railtie> at /tmp/build_1d54ec012e4f364c02d3ecd401b5a13a/vendor/bundle/ruby/2.2.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:58)
remote:        DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
remote:        Please register a mime type using `register_mime_type` then
remote:        use `register_compressor` or `register_transformer`.
remote:        https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
remote:        (called from block (2 levels) in <class:Railtie> at /tmp/build_1d54ec012e4f364c02d3ecd401b5a13a/vendor/bundle/ruby/2.2.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:57)
remote:        DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
remote:        Please register a mime type using `register_mime_type` then
remote:        use `register_compressor` or `register_transformer`.
remote:        https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
remote:        (called from block (2 levels) in <class:Railtie> at /tmp/build_1d54ec012e4f364c02d3ecd401b5a13a/vendor/bundle/ruby/2.2.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:58)
remote:        I, [2016-10-03T07:36:41.235505 #846]  INFO -- : Writing /tmp/build_1d54ec012e4f364c02d3ecd401b5a13a/public/assets/application-301bddf7f0c38b48ddbc93471f8b1869c5c60a22fd4ee6a8e4510ef22bd8b9ec.js
remote:        I, [2016-10-03T07:36:41.256014 #846]  INFO -- : Writing /tmp/build_1d54ec012e4f364c02d3ecd401b5a13a/public/assets/application-301bddf7f0c38b48ddbc93471f8b1869c5c60a22fd4ee6a8e4510ef22bd8b9ec.js.gz
remote:        I, [2016-10-03T07:36:41.264659 #846]  INFO -- : Writing /tmp/build_1d54ec012e4f364c02d3ecd401b5a13a/public/assets/application-e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855.css
remote:        I, [2016-10-03T07:36:41.265059 #846]  INFO -- : Writing /tmp/build_1d54ec012e4f364c02d3ecd401b5a13a/public/assets/application-e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855.css.gz
remote:        Asset precompilation completed (3.72s)
remote:        Cleaning assets
remote:        Running: rake assets:clean
remote:        DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
remote:        Please register a mime type using `register_mime_type` then
remote:        use `register_compressor` or `register_transformer`.
remote:        https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
remote:        (called from block (2 levels) in <class:Railtie> at /tmp/build_1d54ec012e4f364c02d3ecd401b5a13a/vendor/bundle/ruby/2.2.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:57)
remote:        DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
remote:        Please register a mime type using `register_mime_type` then
remote:        use `register_compressor` or `register_transformer`.
remote:        https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
remote:        (called from block (2 levels) in <class:Railtie> at /tmp/build_1d54ec012e4f364c02d3ecd401b5a13a/vendor/bundle/ruby/2.2.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:58)
remote:        DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
remote:        Please register a mime type using `register_mime_type` then
remote:        use `register_compressor` or `register_transformer`.
remote:        https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
remote:        (called from block (2 levels) in <class:Railtie> at /tmp/build_1d54ec012e4f364c02d3ecd401b5a13a/vendor/bundle/ruby/2.2.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:57)
remote:        DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
remote:        Please register a mime type using `register_mime_type` then
remote:        use `register_compressor` or `register_transformer`.
remote:        https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
remote:        (called from block (2 levels) in <class:Railtie> at /tmp/build_1d54ec012e4f364c02d3ecd401b5a13a/vendor/bundle/ruby/2.2.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:58)
remote:        DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
remote:        Please register a mime type using `register_mime_type` then
remote:        use `register_compressor` or `register_transformer`.
remote:        https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
remote:        (called from block (2 levels) in <class:Railtie> at /tmp/build_1d54ec012e4f364c02d3ecd401b5a13a/vendor/bundle/ruby/2.2.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:57)
remote:        DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
remote:        Please register a mime type using `register_mime_type` then
remote:        use `register_compressor` or `register_transformer`.
remote:        https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
remote:        (called from block (2 levels) in <class:Railtie> at /tmp/build_1d54ec012e4f364c02d3ecd401b5a13a/vendor/bundle/ruby/2.2.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:58)
remote: 
remote: ###### WARNING:
remote:        You have not declared a Ruby version in your Gemfile.
remote:        To set your Ruby version add this line to your Gemfile:
remote:        ruby '2.2.4'
remote:        # See https://devcenter.heroku.com/articles/ruby-versions for more information.
remote: 
remote: ###### WARNING:
remote:        No Procfile detected, using the default web server.
remote:        We recommend explicitly declaring how to boot your server process via a Procfile.
remote:        https://devcenter.heroku.com/articles/ruby-default-web-server
remote: 
remote: -----> Discovering process types
remote:        Procfile declares types     -> (none)
remote:        Default types for buildpack -> console, rake, web, worker
remote: 
remote: -----> Compressing...
remote:        Done: 30.3M
remote: -----> Launching...
remote:        Released v5
remote:        https://salty-crag-54097.herokuapp.com/ deployed to Heroku
remote: 
remote: Verifying deploy... done.
To https://git.heroku.com/salty-crag-54097.git
 * [new branch]      master -> master
ejima_kazunori:~/workspace/toy_app (master) $ 
```
# 2.2 Usersリソース
```
ejima_kazunori:~/workspace/toy_app (master) $ rails generate scaffold User name:string email:string
DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
Please register a mime type using `register_mime_type` then
use `register_compressor` or `register_transformer`.
https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
 (called from block (2 levels) in <class:Railtie> at /usr/local/rvm/gems/ruby-2.3.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:57)
DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
Please register a mime type using `register_mime_type` then
use `register_compressor` or `register_transformer`.
https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
 (called from block (2 levels) in <class:Railtie> at /usr/local/rvm/gems/ruby-2.3.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:58)
      invoke  active_record
      create    db/migrate/20161004065314_create_users.rb
      create    app/models/user.rb
      invoke    test_unit
      create      test/models/user_test.rb
      create      test/fixtures/users.yml
      invoke  resource_route
       route    resources :users
      invoke  scaffold_controller
      create    app/controllers/users_controller.rb
      invoke    erb
      create      app/views/users
      create      app/views/users/index.html.erb
      create      app/views/users/edit.html.erb
      create      app/views/users/show.html.erb
      create      app/views/users/new.html.erb
      create      app/views/users/_form.html.erb
      invoke    test_unit
      create      test/controllers/users_controller_test.rb
      invoke    helper
      create      app/helpers/users_helper.rb
      invoke      test_unit
      invoke    jbuilder
      create      app/views/users/index.json.jbuilder
      create      app/views/users/show.json.jbuilder
      invoke  assets
      invoke    coffee
      create      app/assets/javascripts/users.coffee
      invoke    scss
      create      app/assets/stylesheets/users.scss
      invoke  scss
      create    app/assets/stylesheets/scaffolds.scss
ejima_kazunori:~/workspace/toy_app (master) $ bundle exec rake db:migrate
DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
Please register a mime type using `register_mime_type` then
use `register_compressor` or `register_transformer`.
https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
 (called from block (2 levels) in <class:Railtie> at /usr/local/rvm/gems/ruby-2.3.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:57)
DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
Please register a mime type using `register_mime_type` then
use `register_compressor` or `register_transformer`.
https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
 (called from block (2 levels) in <class:Railtie> at /usr/local/rvm/gems/ruby-2.3.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:58)
== 20161004065314 CreateUsers: migrating ======================================
-- create_table(:users)
   -> 0.0025s
== 20161004065314 CreateUsers: migrated (0.0027s) =============================

ejima_kazunori:~/workspace/toy_app (master) $ 
```
# 2.3 Micropostsリソース
```
ejima_kazunori:~/workspace $ cd toy_app/
ejima_kazunori:~/workspace/toy_app (master) $ rails generate scaffold Micropost content:text user_id:integer
DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
Please register a mime type using `register_mime_type` then
use `register_compressor` or `register_transformer`.
https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
 (called from block (2 levels) in <class:Railtie> at /usr/local/rvm/gems/ruby-2.3.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:57)
DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
Please register a mime type using `register_mime_type` then
use `register_compressor` or `register_transformer`.
https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
 (called from block (2 levels) in <class:Railtie> at /usr/local/rvm/gems/ruby-2.3.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:58)
      invoke  active_record
      create    db/migrate/20161007021239_create_microposts.rb
      create    app/models/micropost.rb
      invoke    test_unit
      create      test/models/micropost_test.rb
      create      test/fixtures/microposts.yml
      invoke  resource_route
       route    resources :microposts
      invoke  scaffold_controller
      create    app/controllers/microposts_controller.rb
      invoke    erb
      create      app/views/microposts
      create      app/views/microposts/index.html.erb
      create      app/views/microposts/edit.html.erb
      create      app/views/microposts/show.html.erb
      create      app/views/microposts/new.html.erb
      create      app/views/microposts/_form.html.erb
      invoke    test_unit
      create      test/controllers/microposts_controller_test.rb
      invoke    helper
      create      app/helpers/microposts_helper.rb
      invoke      test_unit
      invoke    jbuilder
      create      app/views/microposts/index.json.jbuilder
      create      app/views/microposts/show.json.jbuilder
      invoke  assets
      invoke    coffee
      create      app/assets/javascripts/microposts.coffee
      invoke    scss
      create      app/assets/stylesheets/microposts.scss
      invoke  scss
   identical    app/assets/stylesheets/scaffolds.scss
ejima_kazunori:~/workspace/toy_app (master) $ bundle exec rake db:migrate
DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
Please register a mime type using `register_mime_type` then
use `register_compressor` or `register_transformer`.
https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
 (called from block (2 levels) in <class:Railtie> at /usr/local/rvm/gems/ruby-2.3.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:57)
DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
Please register a mime type using `register_mime_type` then
use `register_compressor` or `register_transformer`.
https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
 (called from block (2 levels) in <class:Railtie> at /usr/local/rvm/gems/ruby-2.3.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:58)
== 20161007021239 CreateMicroposts: migrating =================================
-- create_table(:microposts)
   -> 0.0024s
== 20161007021239 CreateMicroposts: migrated (0.0026s) ========================

ejima_kazunori:~/workspace/toy_app (master) $ git status
On branch master
Your branch is ahead of 'origin/master' by 1 commit.
  (use "git push" to publish your local commits)
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

        modified:   config/routes.rb

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        app/assets/javascripts/microposts.coffee
        app/assets/javascripts/users.coffee
        app/assets/stylesheets/microposts.scss
        app/assets/stylesheets/scaffolds.scss
        app/assets/stylesheets/users.scss
        app/controllers/microposts_controller.rb
        app/controllers/users_controller.rb
        app/helpers/microposts_helper.rb
        app/helpers/users_helper.rb
        app/models/micropost.rb
        app/models/user.rb
        app/views/microposts/
        app/views/users/
        db/migrate/
        db/schema.rb
        test/controllers/microposts_controller_test.rb
        test/controllers/users_controller_test.rb
        test/fixtures/microposts.yml
        test/fixtures/users.yml
        test/models/micropost_test.rb
        test/models/user_test.rb

no changes added to commit (use "git add" and/or "git commit -a")
ejima_kazunori:~/workspace/toy_app (master) $ git log
commit bdae409bb1745c8477c449eba400005c09d7f423
Author: Ejima Kazunori <ejima.kazunori@technopro.com>
Date:   Mon Oct 3 07:35:09 2016 +0000

    Add hello

commit 49c5232712de8811f4e6281ceea083d7c20431aa
Author: Ejima Kazunori <ejima.kazunori@technopro.com>
Date:   Mon Oct 3 07:26:18 2016 +0000

    Initialize repository
ejima_kazunori:~/workspace/toy_app (master) $ rails console
Loading development environment (Rails 4.2.2)
2.3.0 :001 > first_user = User.first
  User Load (0.3ms)  SELECT  "users".* FROM "users"  ORDER BY "users"."id" ASC LIMIT 1
 => #<User id: 1, name: "Michjael Hartl", email: "michale@example.com", created_at: "2016-10-04 06:58:13", updated_at: "2016-10-04 06:58:13"> 
2.3.0 :002 > first_user.microposts
  Micropost Load (0.9ms)  SELECT "microposts".* FROM "microposts" WHERE "microposts"."user_id" = ?  [["user_id", 1]]
 => #<ActiveRecord::Associations::CollectionProxy [#<Micropost id: 1, content: "First micropost!", user_id: 1, created_at: "2016-10-07 02:23:45", updated_at: "2016-10-07 02:23:45">, #<Micropost id: 2, content: "Second micropost", user_id: 1, created_at: "2016-10-07 02:24:17", updated_at: "2016-10-07 02:24:17">]> 
2.3.0 :003 > micropost = first_user.microposts.first
 => #<Micropost id: 1, content: "First micropost!", user_id: 1, created_at: "2016-10-07 02:23:45", updated_at: "2016-10-07 02:23:45"> 
2.3.0 :004 > micropost.user
 => #<User id: 1, name: "Michjael Hartl", email: "michale@example.com", created_at: "2016-10-04 06:58:13", updated_at: "2016-10-04 06:58:13"> 
2.3.0 :005 > exit
ejima_kazunori:~/workspace/toy_app (master) $ git add -A
ejima_kazunori:~/workspace/toy_app (master) $ git commit -m "Finish toy app"
[master 3e3b3e1] Finish toy app
 35 files changed, 595 insertions(+), 1 deletion(-)
 create mode 100644 app/assets/javascripts/microposts.coffee
 create mode 100644 app/assets/javascripts/users.coffee
 create mode 100644 app/assets/stylesheets/microposts.scss
 create mode 100644 app/assets/stylesheets/scaffolds.scss
 create mode 100644 app/assets/stylesheets/users.scss
 create mode 100644 app/controllers/microposts_controller.rb
 create mode 100644 app/controllers/users_controller.rb
 create mode 100644 app/helpers/microposts_helper.rb
 create mode 100644 app/helpers/users_helper.rb
 create mode 100644 app/models/micropost.rb
 create mode 100644 app/models/user.rb
 create mode 100644 app/views/microposts/_form.html.erb
 create mode 100644 app/views/microposts/edit.html.erb
 create mode 100644 app/views/microposts/index.html.erb
 create mode 100644 app/views/microposts/index.json.jbuilder
 create mode 100644 app/views/microposts/new.html.erb
 create mode 100644 app/views/microposts/show.html.erb
 create mode 100644 app/views/microposts/show.json.jbuilder
 create mode 100644 app/views/users/_form.html.erb
 create mode 100644 app/views/users/edit.html.erb
 create mode 100644 app/views/users/index.html.erb
 create mode 100644 app/views/users/index.json.jbuilder
 create mode 100644 app/views/users/new.html.erb
 create mode 100644 app/views/users/show.html.erb
 create mode 100644 app/views/users/show.json.jbuilder
 create mode 100644 db/migrate/20161004065314_create_users.rb
 create mode 100644 db/migrate/20161007021239_create_microposts.rb
 create mode 100644 db/schema.rb
 create mode 100644 test/controllers/microposts_controller_test.rb
 create mode 100644 test/controllers/users_controller_test.rb
 create mode 100644 test/fixtures/microposts.yml
 create mode 100644 test/fixtures/users.yml
 create mode 100644 test/models/micropost_test.rb
 create mode 100644 test/models/user_test.rb
ejima_kazunori:~/workspace/toy_app (master) $ git push
Username for 'https://github.com': EjimaKazunori
Password for 'https://EjimaKazunori@github.com': 
Counting objects: 60, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (58/58), done.
Writing objects: 100% (60/60), 8.73 KiB | 0 bytes/s, done.
Total 60 (delta 15), reused 0 (delta 0)
remote: Resolving deltas: 100% (15/15), completed with 5 local objects.
To https://github.com/EjimaKazunori/toy_app.git
   49c5232..3e3b3e1  master -> master
ejima_kazunori:~/workspace/toy_app (master) $ 
```
### Herokuへの展開でエラー
パスワードを変更したから発生[HTTP Git authentication](https://devcenter.heroku.com/articles/git#http-git-authentication)
```
ejima_kazunori:~/workspace/toy_app (master) $ git push heroku
Username for 'https://git.heroku.com': EjimaKazunori
Password for 'https://EjimaKazunori@git.heroku.com': 
remote: !       WARNING:
remote: !       Do not authenticate with username and password using git.
remote: !       Run `heroku login` to update your credentials, then retry the git command.
remote: !       See documentation for details: https://devcenter.heroku.com/articles/http-git#authentication
fatal: Authentication failed for 'https://git.heroku.com/salty-crag-54097.git/'
ejima_kazunori:~/workspace/toy_app (master) $ heroku login
Enter your Heroku credentials.
Email: ejima.kazunori@technopro.com
Password (typing will be hidden): 
Logged in as ejima.kazunori@technopro.com
ejima_kazunori:~/workspace/toy_app (master) $ git push heroku
Counting objects: 53, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (51/51), done.
Writing objects: 100% (53/53), 8.19 KiB | 0 bytes/s, done.
Total 53 (delta 9), reused 0 (delta 0)
remote: Compressing source files... done.
remote: Building source:
remote: 
remote: -----> Ruby app detected
remote: -----> Compiling Ruby/Rails
remote: -----> Using Ruby version: ruby-2.2.4
remote: -----> Installing dependencies using bundler 1.11.2
remote:        Running: bundle install --without development:test --path vendor/bundle --binstubs vendor/bundle/bin -j4 --deployment
remote:        Warning: the running version of Bundler is older than the version that created the lockfile. We suggest you upgrade to the latest version of Bundler by running `gem install bundler`.
remote:        Using rake 11.3.0
remote:        Using i18n 0.7.0
remote:        Using json 1.8.3
remote:        Using minitest 5.9.1
remote:        Using thread_safe 0.3.5
remote:        Using builder 3.2.2
remote:        Using erubis 2.7.0
remote:        Using mini_portile2 2.1.0
remote:        Using pkg-config 1.1.7
remote:        Using rack 1.6.4
remote:        Using mime-types-data 3.2016.0521
remote:        Using arel 6.0.3
remote:        Using coffee-script-source 1.10.0
remote:        Using execjs 2.7.0
remote:        Using thor 0.19.1
remote:        Using concurrent-ruby 1.0.2
remote:        Using multi_json 1.12.1
remote:        Using pg 0.17.1
remote:        Using bundler 1.11.2
remote:        Using rails_serve_static_assets 0.0.5
remote:        Using rails_stdout_logging 0.0.5
remote:        Using sass 3.4.22
remote:        Using tilt 1.4.1
remote:        Using rdoc 4.2.2
remote:        Using tzinfo 1.2.2
remote:        Using nokogiri 1.6.8
remote:        Using mime-types 3.1
remote:        Using coffee-script 2.4.1
remote:        Using uglifier 2.5.3
remote:        Using rack-test 0.6.3
remote:        Using sprockets 3.7.0
remote:        Using rails_12factor 0.0.2
remote:        Using sdoc 0.4.0
remote:        Using activesupport 4.2.2
remote:        Using mail 2.6.4
remote:        Using loofah 2.0.3
remote:        Using rails-deprecated_sanitizer 1.0.3
remote:        Using globalid 0.3.7
remote:        Using activemodel 4.2.2
remote:        Using jbuilder 2.2.3
remote:        Using rails-html-sanitizer 1.0.3
remote:        Using rails-dom-testing 1.0.7
remote:        Using activerecord 4.2.2
remote:        Using activejob 4.2.2
remote:        Using actionview 4.2.2
remote:        Using actionpack 4.2.2
remote:        Using actionmailer 4.2.2
remote:        Using railties 4.2.2
remote:        Using sprockets-rails 3.2.0
remote:        Using coffee-rails 4.1.0
remote:        Using jquery-rails 4.0.3
remote:        Using rails 4.2.2
remote:        Using sass-rails 5.0.2
remote:        Using turbolinks 2.3.0
remote:        Bundle complete! 14 Gemfile dependencies, 54 gems now installed.
remote:        Gems in the groups development and test were not installed.
remote:        Bundled gems are installed into ./vendor/bundle.
remote:        Bundle completed (0.37s)
remote:        Cleaning up the bundler cache.
remote:        Warning: the running version of Bundler is older than the version that created the lockfile. We suggest you upgrade to the latest version of Bundler by running `gem install bundler`.
remote: -----> Preparing app for Rails asset pipeline
remote:        Running: rake assets:precompile
remote:        DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
remote:        Please register a mime type using `register_mime_type` then
remote:        use `register_compressor` or `register_transformer`.
remote:        https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
remote:        (called from block (2 levels) in <class:Railtie> at /tmp/build_a302d8181072657887007e0454b91ee9/vendor/bundle/ruby/2.2.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:57)
remote:        DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
remote:        Please register a mime type using `register_mime_type` then
remote:        use `register_compressor` or `register_transformer`.
remote:        https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
remote:        (called from block (2 levels) in <class:Railtie> at /tmp/build_a302d8181072657887007e0454b91ee9/vendor/bundle/ruby/2.2.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:58)
remote:        DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
remote:        Please register a mime type using `register_mime_type` then
remote:        use `register_compressor` or `register_transformer`.
remote:        https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
remote:        (called from block (2 levels) in <class:Railtie> at /tmp/build_a302d8181072657887007e0454b91ee9/vendor/bundle/ruby/2.2.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:57)
remote:        DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
remote:        Please register a mime type using `register_mime_type` then
remote:        use `register_compressor` or `register_transformer`.
remote:        https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
remote:        (called from block (2 levels) in <class:Railtie> at /tmp/build_a302d8181072657887007e0454b91ee9/vendor/bundle/ruby/2.2.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:58)
remote:        DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
remote:        Please register a mime type using `register_mime_type` then
remote:        use `register_compressor` or `register_transformer`.
remote:        https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
remote:        (called from block (2 levels) in <class:Railtie> at /tmp/build_a302d8181072657887007e0454b91ee9/vendor/bundle/ruby/2.2.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:57)
remote:        DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
remote:        Please register a mime type using `register_mime_type` then
remote:        use `register_compressor` or `register_transformer`.
remote:        https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
remote:        (called from block (2 levels) in <class:Railtie> at /tmp/build_a302d8181072657887007e0454b91ee9/vendor/bundle/ruby/2.2.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:58)
remote:        I, [2016-10-07T03:19:03.298272 #263]  INFO -- : Writing /tmp/build_a302d8181072657887007e0454b91ee9/public/assets/application-384f25b59c37eb88d58ce51ab0ea84edcdeaef1099f5c1f5b98c134ddabad7c8.js
remote:        I, [2016-10-07T03:19:03.298822 #263]  INFO -- : Writing /tmp/build_a302d8181072657887007e0454b91ee9/public/assets/application-384f25b59c37eb88d58ce51ab0ea84edcdeaef1099f5c1f5b98c134ddabad7c8.js.gz
remote:        I, [2016-10-07T03:19:03.349901 #263]  INFO -- : Writing /tmp/build_a302d8181072657887007e0454b91ee9/public/assets/application-0723cb9a2dd5a514d954f70e0fe0b89f6f9f1ae3a375c182f43b5f2b57e9c869.css
remote:        I, [2016-10-07T03:19:03.350094 #263]  INFO -- : Writing /tmp/build_a302d8181072657887007e0454b91ee9/public/assets/application-0723cb9a2dd5a514d954f70e0fe0b89f6f9f1ae3a375c182f43b5f2b57e9c869.css.gz
remote:        Asset precompilation completed (3.63s)
remote:        Cleaning assets
remote:        Running: rake assets:clean
remote:        DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
remote:        Please register a mime type using `register_mime_type` then
remote:        use `register_compressor` or `register_transformer`.
remote:        https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
remote:        (called from block (2 levels) in <class:Railtie> at /tmp/build_a302d8181072657887007e0454b91ee9/vendor/bundle/ruby/2.2.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:57)
remote:        DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
remote:        Please register a mime type using `register_mime_type` then
remote:        use `register_compressor` or `register_transformer`.
remote:        https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
remote:        (called from block (2 levels) in <class:Railtie> at /tmp/build_a302d8181072657887007e0454b91ee9/vendor/bundle/ruby/2.2.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:58)
remote:        DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
remote:        Please register a mime type using `register_mime_type` then
remote:        use `register_compressor` or `register_transformer`.
remote:        https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
remote:        (called from block (2 levels) in <class:Railtie> at /tmp/build_a302d8181072657887007e0454b91ee9/vendor/bundle/ruby/2.2.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:57)
remote:        DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
remote:        Please register a mime type using `register_mime_type` then
remote:        use `register_compressor` or `register_transformer`.
remote:        https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
remote:        (called from block (2 levels) in <class:Railtie> at /tmp/build_a302d8181072657887007e0454b91ee9/vendor/bundle/ruby/2.2.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:58)
remote:        DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
remote:        Please register a mime type using `register_mime_type` then
remote:        use `register_compressor` or `register_transformer`.
remote:        https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
remote:        (called from block (2 levels) in <class:Railtie> at /tmp/build_a302d8181072657887007e0454b91ee9/vendor/bundle/ruby/2.2.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:57)
remote:        DEPRECATION WARNING: Sprockets method `register_engine` is deprecated.
remote:        Please register a mime type using `register_mime_type` then
remote:        use `register_compressor` or `register_transformer`.
remote:        https://github.com/rails/sprockets/blob/master/guides/extending_sprockets.md#supporting-all-versions-of-sprockets-in-processors
remote:        (called from block (2 levels) in <class:Railtie> at /tmp/build_a302d8181072657887007e0454b91ee9/vendor/bundle/ruby/2.2.0/gems/sass-rails-5.0.2/lib/sass/rails/railtie.rb:58)
remote: 
remote: ###### WARNING:
remote:        You have not declared a Ruby version in your Gemfile.
remote:        To set your Ruby version add this line to your Gemfile:
remote:        ruby '2.2.4'
remote:        # See https://devcenter.heroku.com/articles/ruby-versions for more information.
remote: 
remote: ###### WARNING:
remote:        No Procfile detected, using the default web server.
remote:        We recommend explicitly declaring how to boot your server process via a Procfile.
remote:        https://devcenter.heroku.com/articles/ruby-default-web-server
remote: 
remote: -----> Discovering process types
remote:        Procfile declares types     -> (none)
remote:        Default types for buildpack -> console, rake, web, worker
remote: 
remote: -----> Compressing...
remote:        Done: 30.4M
remote: -----> Launching...
remote:        Released v6
remote:        https://salty-crag-54097.herokuapp.com/ deployed to Heroku
remote: 
remote: Verifying deploy... done.
To https://git.heroku.com/salty-crag-54097.git
   bdae409..3e3b3e1  master -> master
ejima_kazunori:~/workspace/toy_app (master) $ heroku run rake db:migrate
Running rake db:migrate on ⬢ salty-crag-54097... up, run.4531
   (9.3ms)  CREATE TABLE "schema_migrations" ("version" character varying NOT NULL) 
   (4.5ms)  CREATE UNIQUE INDEX  "unique_schema_migrations" ON "schema_migrations"  ("version")
  ActiveRecord::SchemaMigration Load (0.6ms)  SELECT "schema_migrations".* FROM "schema_migrations"
Migrating to CreateUsers (20161004065314)
   (0.5ms)  BEGIN
== 20161004065314 CreateUsers: migrating ======================================
-- create_table(:users)
   (12.0ms)  CREATE TABLE "users" ("id" serial primary key, "name" character varying, "email" character varying, "created_at" timestamp NOT NULL, "updated_at" timestamp NOT NULL) 
   -> 0.0129s
== 20161004065314 CreateUsers: migrated (0.0130s) =============================

  SQL (0.6ms)  INSERT INTO "schema_migrations" ("version") VALUES ($1)  [["version", "20161004065314"]]
   (2.1ms)  COMMIT
Migrating to CreateMicroposts (20161007021239)
   (0.4ms)  BEGIN
== 20161007021239 CreateMicroposts: migrating =================================
-- create_table(:microposts)
   (5.4ms)  CREATE TABLE "microposts" ("id" serial primary key, "content" text, "user_id" integer, "created_at" timestamp NOT NULL, "updated_at" timestamp NOT NULL) 
   -> 0.0058s
== 20161007021239 CreateMicroposts: migrated (0.0059s) ========================

  SQL (0.5ms)  INSERT INTO "schema_migrations" ("version") VALUES ($1)  [["version", "20161007021239"]]
   (2.1ms)  COMMIT
ejima_kazunori:~/workspace/toy_app (master) $ 
```
