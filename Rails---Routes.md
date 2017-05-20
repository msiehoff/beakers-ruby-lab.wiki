`/config/routes.rb`

```
ZombieTwitter::Application.routes.draw.do
  resources :tweets #restful routes

  # / (root of application)
  root to: 'tweets#index'

  # Custom Route (to existing rails route)
  #{method} '{route}' => '{resource}#{route}', as: '{link_to_name}'
  get '/new_tweet' => 'tweets#new', as: 'all_routes'

  # Redirect
  get '/all' => redirect('/tweets')

  # Parameter in url segment
  get 'local_tweets/:zipcode' => 'tweets#index'

end
```