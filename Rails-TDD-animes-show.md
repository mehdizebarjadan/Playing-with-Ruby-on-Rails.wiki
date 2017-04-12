###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [TDD](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD) > animes#show

* [animes#index](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-index)
* [animes#new](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-new)
* [animes#create](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-create)

**spec/features/show_anime_spec.rb**
```
require 'rails_helper'

RSpec.describe 'show anime' do
  it 'displays information about anime' do
    anime = Anime.create(name: "Naruto")

    visit "/animes/#{anime.id}"
    expect(page).to have_text(anime.name)
  end
end
```
run the test:
```
rspec spec
```
you'll get an error    
...   
**config/routes.rb**
```
get 'animes/:id' => 'animes#show'
```
run the test:
```
rspec spec
```
you'll get an error    
...   
**app/controller/animes_controller.rb**
```
class AnimesController < ApplicationControlller
  def index
    @animes = Anime.all
  end

  def new

  end

  def create
    Anime.create(name: params[:name])
    redirect_to '/animes'
  end

  def show
    @anime = Anime.find(params[:id])
  end
end
```
run the test:
```
rspec spec
```
you'll get an error    
...   
**app/views/animes/show.html.erb**
```
<%= @anime.name %>
```

* [animes#edit](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-edit)
* [animes#update](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-update)
* [animes#destroy](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-destroy)
