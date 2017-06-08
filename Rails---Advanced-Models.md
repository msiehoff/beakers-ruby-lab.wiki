### Named Scopes & Callbacks

An abbreviated way to access a limited view into a list of models (i.e. active_billing, submitted_lessons...etc.)

```
class Zombie< ActiveRecord::Base
  # named scope
  scope :rotting, where(rotting: true)
  scope :fresh, where("age < 20")

  # callback
  before_save :make_rotting

  def make_rotting
    # read doesn't require self here because of scope
    if age > 20
      # write does, since it would create an instance var
      self.rotting = true
    end
  end
end

class RottingZombiesController < ApplicationController
  def index
    @rotting_zombies = Zombie.rotting
  end
end
```

### Returning false will halt
```
class Brain < ActiveRecord::Base
  before_save :taste
  def taste
    # returning false would stop execution of save here
    false
  end
end
```

**All Callbacks**
`before_{callback}` and `after_callback` for each:
Can have multiple of each callback execute.
Returning false in any of these will stop execution

- validation
- save
- create
- update
- destroy

__**Useful Example**__ `before_destroy` set deleted flag, then return false for a soft delete.