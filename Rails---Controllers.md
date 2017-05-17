`/{model}/1`

`/{app}/controllers/{model}_controller.rb`

`/{app}/views/{model}/show.html.erb`

All of these are wired up by Rails (convention over configuration or convention removes the needs for configuration)

**Controller**
```
class TweetController < ApplicationController
  // show action
  def show
    @tweet = Tweet.find(1)
  end
end
```

**View**

```
<p>Tweet Status: <% @tweet.status%></p>
```

`@` symbol in Ruby for an instance variable
Views have access to instance variables defined in the controller.