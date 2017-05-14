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

### Update
```
t = Tweet.find(3)
t.status = 'new-status'
t.save
```

### Delete
```
t = Tweet.find(3)
t.destroy
```