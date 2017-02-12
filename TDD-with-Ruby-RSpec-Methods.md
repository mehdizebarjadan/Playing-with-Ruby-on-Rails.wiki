###  [Home](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki)   > [Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/Ruby-language) > [TDD with Ruby](https://github.com/mehdizebarjadan/Playing-with-Ruby-on-Rails/wiki/TDD-with-Ruby) > RSpec Methods

# RSpec methods
There are a ton of useful RSpec methods. Here is a list of some very common ones and what they do.

### describe 
`describe` accepts a string or class. It is used to organize specs.
```
RSpec.describe SOME_CLASS do
end
```
### it 
`it` is what describes the spec. It optionally takes a string.
```
it 'SOME STRING' do
end
```
### expect()
to `expect().to` is RSpec’s assertion syntax.
```
expect([].length).to eq(0)
```
### expect().not_to 
`expect().not_to` is the inverse of `expect().to`.
```
expect([1,2,3,4].length).not_to eq(0)
```
### before 
`before` runs the specified block before each test. Helps you keep from repeating code.
```
before do
  @a = Array.new
end
expect(@a.length).to eq(0)
```
All together we can create an RSpec like so:
```
RSpec.describe Array do
  before do
    @a = Array.new
  end
  it 'tests the length of the array' do
    expect(@a.length).to eq(0)
  end
end
```