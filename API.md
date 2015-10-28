# API

## `Meteor.loginWith<Service>`

This function should try to login a user. It should throw an exception if
* account doesn't exists
* credentials are invalid

## `Meteor.createUserWith<Service>`

This should try to create a user.
If used when already logged in, should not login to the newly created user.
It should throw an exception if
* account already exist

`Meteor.createUser` will be aliased as `Meteor.createUserWithPassword`.

`Meteor.createUserWithoutService` could be implemented to create a user without any service. I'd rather see this as `Meteor.createUser` though.

## `Meteor.connectWith<Service>`

This should try to add the `Service` to the provided user(selector), defaults to current user.
It should throw an exception if
* another account is already connected with this service account
* this account is already connected with a different service account (same service)


## `Meteor.mergeNextUserCreatedWith(service, callback)`

Add `service` to a list of mergeable services associated with the current user's account and then call callback. The callback should use the service's API to create a new user. The service should create a new user document and pass it to `Accounts.insertUserDoc` on the server. `insertUserDoc`  merge the user doc into the current user's account if permitted by the list of mergeable services. Otherwise, it will create a new account. This allows adding services using any login service provider that uses `Accounts.insertUserDoc` to create new users, which any well-behaved login service provider should already do.

Example usage:

 ```
Meteor.mergeNextUserCreatedWith('password', function () {
    Accounts.createUser(email, password);
})
```
