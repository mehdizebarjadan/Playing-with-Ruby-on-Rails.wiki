###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Rails](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-framework) > [TDD](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Rails-TDD) > animes#new

**spec/features/new_animes_spec.rb**
```
require 'rails_helper'

RSpec.describe 'new anime page' do
  it 'displays correct fields to create new anime' do
    visit '/animes/new'
    expect(page).to have_field('name')
  end
end
```