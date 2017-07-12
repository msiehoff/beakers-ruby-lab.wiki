### Installing in an application
```
gem install rspec
rspec --init
```

`<file-to-test>_spec.rb`

```
class Zombie
  attr_accecssor :name

  def initialize
    @name = 'Ash'
  end
end
```

```
require "zombie"
describe "Zombie" do
  it "is named Ash"
    zombie = Zombie.new
    zombie.name.should == 'Ash'
  end
end
```

__**In the test above**__
`modifier` ==> `should`

`matcher` ==> `==`



**Run Test**
`rspec <full_file_path>`

Make specification pending: `xit` instead of `it` or add `pending` in the middle of the specification