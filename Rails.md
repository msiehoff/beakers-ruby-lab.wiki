# CRUD

### General 

Examples using Tweet object & tweets database table.
// Tweet (ruby class) ⇒ tweets (db table)

### Create

```
 t = Tweet.new
 t.status = 'some-status'
 t.save
```

#### Notes
- rails automatically generates a primary key for us.
- can also pass a hash into {Object}.new
- {Object}.create({hash}) will save the object to the database

### Read

// uppercase & singular model name to access lower case & plural db name

`t = Tweet.find(3)` 

```
// Some other functions
tweets = Tweet.find(3,4,5) // returns array
Tweet.first
Tweet.last
Tweet.all
Tweet.count

Tweet.where(zombie: "ash").order(:zombie).limit(10)

```

### Update
```
t = Tweet.find(3)
t.status = 'new-status'
t.save

// Updating with a hash
t = Tweet.find(2)
t.attributes = {
  status: "status",
  zombie: "Jimbo",
}
t.save

t = Tweet.find(2)
t.update({hash})
```

### Delete
```
t = Tweet.find(3)
t.destroy

t.destroy_all
```

### Models

app/models/{model}.rb (singular & lowercase)

```
class Tweet < ActiveRecord::Base

validates_presence_of :status

end
```

ActiveRecord maps the model to the database table.

Testing in the ruby console:

```
// status is required from the validation in the model
t = Tweet.new
t.save // returns false
t.errors.messages // returns a hash of validation error
t.errors[:status][0] // returns the first specific error for status
```

### Validations

[Documentation](http://guides.rubyonrails.org/active_record_validations.html)

```
validates_presence_of :status
validates_numericality_of :fingers
validates_uniqueness_of :email // validates value is unique in table for this column just before save.  (validation is in the model, not db, so there can be issues with concurrency here)
validates_confirmation_of :terms_of_service
validates_length_of :password, minimum: 3
validates_format_of :email, with: /regex/i
validates_inclusion_of :age, in: 21..99
validates_exclusion_of :age, in: 0..21,
message: "Sorry you're too young"

```

Alternate Syntax 
```
validates :status,
  presence: true
  length: 3
```

### Relationships

```
class Zombie < ActiveRecord::Base
  has_many :tweets // Lowercase & plural important
end

class Tweet < ActiveRecord::Base
  belongs_to :zombie // Notice singular, because of relationship
end
```

Zombie will now have a tweets property
Tweet will now have a zombie property


#### Create with a relationship

```
ash = Zombie.find(1)

// Rails takes care of the mapping here
Tweet.create(status: "some status",
             zombie: ash)
```

### Views

{view}.html.erb

##### Layouts
Views use this layout by default
/app/views/layouts/application.html.erb

Replace with content from view
`<%= yield %>`

##### Views

Including ruby code in the view
` <% t = Tweet.find(1) %>` 

Printing out result from evaluated script
`<%= t.zombie.name %>`

Linking to a 'show' page
`<%= link_to {display_text}, {model_instance}`

Looping in a view
```
<% Tweet.all.each do |tweet| %>
  <td> <%= tweet.status %> </td>
  <td> <%= tweet.zombie.name %> </td>
  <td> <%= link_to "Edit", edit_tweet_path(tweet) %> </td>
  <td> <%= link_to "Destroy", tweet, method: :delete %> </td>
<% end %>
```
