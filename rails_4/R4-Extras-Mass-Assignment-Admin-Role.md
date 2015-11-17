# Description

The application allows the admin attribute of a User model to be set through a mass assignment call. This vulnerability exists because a developer has indicated it is acceptable for any parameters to be pushed into the model instantiation (clarified in the code below). Any time a developer decides to use the `permit!` method on parameters, this introduces a mass assignment issue. In this case, because the User model has an admin attribute, it introduces vertical privilege escalation vulnerability.

# Bug

The bug is introduced within app/controllers/users_controller.rb file:

```ruby
def create
  user = User.new(user_params)
```

```ruby
def user_params
  params.require(:user).permit!
end
```

Any attribute (parameter) setting can be used during a mass assignment call when `permit!` is used. What this means is that conceptually, the following is allowed:

```ruby
# Note the string "true"/"false" or 1/0, etc. can be added to specify the boolean attribute...
# is true or false thanks to ActiveRecord
User.new(
  :email => "email@email.com",
  :admin => "true",
  :password => "h4xx0r",
  :first_name => "Captain",
  :last_name => "Crunch"
)
```

# Hint

Did you provide enough parameters when you created your account? 