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