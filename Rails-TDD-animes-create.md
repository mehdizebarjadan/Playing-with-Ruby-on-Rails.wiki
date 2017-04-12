###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [TDD](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD) > animes#create

* [animes#index](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-index)
* [animes#new](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-new)

**spec/features/create_anime_spec.rb**
```
require 'rails_helper'

RSpec.describe 'creating anime' do
  it 'creates a new anime and redirects to animes page' do
    visit '/animes/new'

    fill_in 'Name', with: 'Naruto'
    click_button 'Create Anime'

    expect(current_path).to eq('/animes')
    expect(page).to have_text('Naruto')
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
post 'animes' => 'animes#create'
```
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
end
```

* [animes#show](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-show)
* [animes#edit](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-edit)
* [animes#update](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-update)
* [animes#destroy](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD-animes-destroy)