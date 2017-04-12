###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [TDD](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD) > animes#index

Writing a test for index page where displays all the animes.
whenever using capybara for test you want to put it in a folder name **features**

**spec/features/list_animes_spec.rb**
```
require 'rails_helper'

RSpec.describe 'listing animes' do
  it 'displays list of existing animes' do
    anime1 = Anime.create(name: "naruto")
    anime1 = Anime.create(name: "bleach")

    visit '/animes'

    expect(page).to have_text(animes1.name)
    expect(page).to have_text(animes2.name)
  end
end

```
run the test:
```
rspec spec
```
you'll get an error

make the model 
```
rails g model Anime name:string
rake db:migrate
```
run the test:
```
rspec spec
```
you'll get an error

go to **config/routes.rb**
```
get 'animes' => 'animes#index'
```
run the test:
```
rspec spec
```
you'll get an error

make the controller   
**app/controller/animes_controller.rb**
```
class AnimesController < ApplicationControlller
end
```