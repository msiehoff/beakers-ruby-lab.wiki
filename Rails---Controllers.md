`/{model}/1`

`/{app}/controllers/{model}_controller.rb`

`/{app}/views/{model}/show.html.erb`

All of these are wired up by Rails (convention over configuration or convention removes the needs for configuration)

**Controller**
```
class TweetController < ApplicationController
  // show action
  def show
    @tweet = Tweet.find(params[:id])
  end
end
```

- By convention, Rails will show the `show` view in `/{app}/Tweet/show.html.erb` once the action's code has executed.
- To render a different view in the controller use `render action: '{view}'`
- Rails generates a `params` hash variable to get parameters from the controller
- param hashes can be nested

**View**

```
<p>Tweet Status: <% @tweet.status%></p>
```

`@` symbol in Ruby for an instance variable
Views have access to instance variables defined in the controller.

**Strong Parameters**

The following code allows users to pass in values for any property in a tweet model.
`Tweet.create(params[:tweet])`

We want to require certain properties to be populated & only permit certain properties to be passed in to create/edit functions with multiple attributes. To do that we can use strong parameters:

`Tweet.create(params[:tweet].require(:status).permit([:status, :location])`


#### Specifying formats accepted by a controller

We can specify what we want our controller for each type of request.

```
class TweetController < ApplicationController
  def show
    @tweet = Tweet.find(params[:id])
    respond_to do |format|
      format.html # shows default view
      format.json: { render json: @tweet }
      format.xml: { render xml: @tweet }
    end
  end
end
```
In order to receive a json or xml response we can add .{format} to the url (i.e. `/Tweet/1.json`)

#### Typical controller actions

- index (show all tweets)
- show (show single tweet)
- new (show form for new tweet)
- create (post to create new tweet)
- edit (show form to edit tweet)
- update (post to edit tweet)
- destroy (delete)

#### Misc

- session[:value] hash for get/set var's specific to user
- flash[:value] similar to viewbag (?)
- redirect_to :path // redirect user to other page
- redirect_to(:path, notice: 'some message...') // equivalent to setting flash[:notice] & redirect


#### Before actions

```
class TweetController < ApplicationController
  before_action :get_tweet, only: [:edit, :update, :destroy]
  before_action :check_auth, only: [:edit, :update, :destroy]

  def get_tweet
    @tweet = Tweet.find(params[:id])
  end

  def check_auth
    # authenticate user
  end

  def show
    @tweet = Tweet.find(params[:id])
  end
end
```

**Create & redirect Challenge**

```
class ZombiesController < ApplicationController
  def create
    @zombie = Zombie.create(zombie_params)
    redirect_to(zombie_path(@zombie.id))
  end

  def show
    @zombie = Zombie.find(zombie_params[:id]) 
  end 
  
  private

  def zombie_params
    params.require(:zombie).permit(:name, :graveyard)
  end
end
```
