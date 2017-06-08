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

### Advanced Relationships
#### Has_one
```
class Zombie < ActiveRecord::Base
  add_index :brains, :zombie_id
  has_one :brain, dependent: :destroy #cascade delete --> validate: true would validate brain on save
end

class Brain < ActiveRecord::Base
  belongs_to :zombie
end
```

#### Include option
By default brain would be included in an `n+1` query (call for each zombie).  To get brains & zombies in one query use `includes`

```
def index
  @zombies = Zombie.includes(:brain).all
```

#### Has_Many :Through
Objective: A zombie may play multiple roles
- captain
- scout
- soldier
- brain taster

We have to create many to many relationships manually (can't scaffold them). We'll call the mapping table `Assignments`. To do this let's write a migration script manually, then update our models.

`db/migrate/xxx_create_assignments.rb`
```
class CreateAssignments < ...
  def change
    create_table :assignments do |t|
      t.integer :zombie_id
      t.integer :role_id
    end
    add_index :assignments, :zombie_id
    add_index :assignments, :role_id
  end
end
```

`db/migrate/xxx_create_roles.rb`
```
class CreateRoles < ...
  def change
    create_table :roles do |t|
      t.string :title
    end
  end
end
```

`Models`
```
class Zombie < ActiveRecord::Base
  has_many :assignments
  has_many :roles, through: :assignments
end

class Role < ActiveRecord::Base
  has_many :assignments
  has_many :zombies, through: :assignments
end

class Assignment < 
  belongs_to :zombie
  belongs_to :role
end
```



