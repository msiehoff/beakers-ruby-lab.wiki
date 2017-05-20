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
- 