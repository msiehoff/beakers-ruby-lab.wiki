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

By convention, Rails will show the `show` view in `/{app}/Tweet/show.html.erb` once the action's code has executed.

To render a different view in the controller use `render action: '{view}'`

**View**

```
<p>Tweet Status: <% @tweet.status%></p>
```

`@` symbol in Ruby for an instance variable
Views have access to instance variables defined in the controller.