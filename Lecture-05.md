### Why should we test?
"Because we are people"

### RSpec

RSpec is a BDD (Behaviour-Driven Development) tool written in Ruby. It was created by Steven R. Baker and now is maintained mainly by David Chelimsky. It is an alternative to Test::Unit (RSpec is build as an extension of this one) included in Ruby and their purpose is quite similar.

The code written using RSpec is called _spec_ (=~ test) than contain _examples_:

```ruby
describe MyClass do
end
```

The whole code is called _spec_. With `describe` starts _example_.