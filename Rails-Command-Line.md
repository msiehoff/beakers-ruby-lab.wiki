- creating rails app
- rails generate

running `rails` in terminal when not in a directory with a rails app gives you options for creating a new application.

`{command} -h` help

`rails s` == `rails server` (which starts the server)

If port 3000 is already in use:
```
# to get the process id of the app that's listening on port 3000
lsof -wni tcp:3000

# to kill that app
kill -9 {PID}
```

**Rails Generate**

`rails generate` gives a list of options
`rails g` (shortcut)

`rails g scaffold {Name} [field:type field:type]` (types are database types)

generates
- migration 
  - (/db/migrate/{timestamp}_create_{model}.rb)
  - automatically adds identity columns id
  - automatically adds created_at & updated_at that are updated by the db
- model
- routing
- controller
- view

`rake db:migrate` runs all outstanding migrations

Ruby 1.9 hash --> `{ name: "Erick" }`
(key can be anything, string, number, symbol...etc.)

**Create migration**
`rails g migration AddEmailAndRottingToZombies email:string rotting:boolean`

This creates a migration file, which we can edit if we need anything beyond the defaults.

This will create:

```
class AddEmailAndRottingToZombies < ActiveRecord::Migration
  def change
    add_column :zombies, :email, :string
    add_column :zombies, :rotting, :boolean, default: false
  end
end
```

migration options:
- `default: <value>`
- `limit: 30`
- `null: false`
- `first: true`
- `unique: true`

Then run `rake db:migrate` to apply the migration

Other useful rake commands
- `rake db:rollback` rolls back latest migration
- `rake db:schema:dump` Dump the current db state (as opposed to running every migration if there are many)
- `rake db:setup` run db schema model (from above)

`rails g migration Remove<Anything>From<Table name>`

For example, `rails g migration RemoveAgeFromZombies age:integer` creates the following migration

```
class RemoveAgeFromZombies < ActiveRecord::Migration
  def up
    remove_column:zombies, :age
  end

  #Added after generation to use for rollback
  def down
    add_column :zombies, :age, :integer
  end
end
```

other functions that can be added to a migration:
- `rename_column :zombies, :bio, :description`
- `rename_table :zombies, :ghouls`
- `drop_table :zombies`
- `change_column :zombies, :age, :integer, limit: 4`
- `change_column_default :zombies, :is_admin, default: true`

**Configurations**

Gemfile.rb: `bundle install` installs dependencies listed here
`/config/database.yml`
