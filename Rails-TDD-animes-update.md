###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [TDD](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD) > animes#update

* [animes#index](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-index)
* [animes#new](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-new)
* [animes#create](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-create)
* [animes#show](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-show)
* [animes#edit](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-edit)

**spec/features/update_anime_spec.rb**
```
require 'rails_helper'

RSpec.describe 'updating anime' do
  it 'should update anime and redirect to anime page' do
    anime = Anime.create(name: "Naruto")

    visit "/animes/#{anime.id}/edit"

    fill_in "Name", with: "Naruta"
    click_button 'Update Anime'

    expect(current_path).to eq('/animes')
    expect(page).to have_text("Naruta")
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
get 'animes/:id' => 'animes#update'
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

  def edit
    @anime = Anime.find(params[:id])
  end

  def update
    anime = Anime.find(params[:id])
    anime.name = params[:name]
    anime.save
   
    redirect_to '/animes'
  end
end
```

* [animes#destroy](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-destroy)