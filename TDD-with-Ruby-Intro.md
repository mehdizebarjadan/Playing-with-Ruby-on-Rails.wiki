###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [TDD with Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/TDD-with-Ruby) > Intro

[ [+] ](https://ruby-doc.org/core-2.2.2/Class.html) [Class documentation](https://ruby-doc.org/core-2.2.2/Class.html)

First, we write the test, then we make it pass with the minimal amount of code, and finally we refactor.

### RSpec
RSpec is a testing library for Ruby that has become the standard for Ruby developers. It provides a very natural way of writing tests where even someone with no programming background can get a sense of what each test is testing. This is important because now we can include clients in the TDD process and list out the various specs needed for the application with tests.
```
gem install rspec
```

### SSL Errors
If you get an error that looks like this:
```
openssl::ssl::sslerror: ssl_connect returned=1 errno=0 state=sslv3 read server certificate b: certificate verify failed
```
```
could not load openssl. you must recompile ruby with openssl support or change the sources in your gemfile from 'https' to 'http'. instructions for compiling with openssl using rvm are available at rvm.io/packages/openssl.
```
It means that your SSL certificate is outdated and will have to be updated. When we install a Ruby Gem or start a new Rails project, we will be making a secure connection to the Ruby Gems website which requires your SSL certificate to be up to date. There are solutions to this problem.

[Mac and Windows Solutions](http://railsapps.github.io/openssl-certificate-verify-failed.html)

[Windows Solution](https://gist.github.com/fnichol/867550)