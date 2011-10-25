### Why should we test?
"Because we are people"

### RSpec

RSpec is a BDD (Behaviour-Driven Development) tool written in Ruby. It was created by Steven R. Baker and now is maintained mainly by David Chelimsky. It is an alternative to Test::Unit (RSpec is build as an extension of this one) included in Ruby and their purpose is quite similar.

The code written using RSpec is called _spec_ than contain _example(s)_. Both words (_spec_ and _example_) are synonyms for _test_.

```ruby
describe Passport do
  it 'is valid?' do
    Passport.new.valid?.should be_true # alternative variant (and much better) is Passport.new.should be_valid
  end
end
```

The whole code is _spec_ and _example_ is the part starting with `it`.