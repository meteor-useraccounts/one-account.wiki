# API

## The options object

The new API provides a consistent interface across login service providers. This makes it easier to write general-purpose accounts UI packages. The key to the consistent interface is the options object.

Here is an example:

```
options = {
  treatAs: 'createUser', // Used when calling legacy providers, see Accounts.setMethodOptions()
  username: 'elpresidente',
  email: 'george.washington@gmail.com',
  appData: appSpecificObjectWithOtherDataProvidedDuringRegistrationEtc
  otherReservedOrNonconflictingPropName: value,
  ...
  oauth: oauthSpecificOptions
  services: {
    google: googleSpecificOptions,
    password: passwordSpecificOptions,
   ...
  }
}
```

The idea is to document and reserve some property names, and provide `services` so that services can use namespaced options as needed.

## Client-side

### `Accounts.login(service, options, callback)`

This function should try to login a user. It should throw an exception if
* account doesn't exists
* credentials are invalid

### `Accounts.createUser(service, options, callback)`

This should try to create a user.
If used when already logged in, should not login to the newly created user.
It should throw an exception if
* account already exist

### `Accounts.addService(service, options, callback)`

This should try to add the `service` to the provided user(selector), defaults to current user.
It should throw an exception if
* another account is already connected with this service account
* this account is already connected with a different service account (same service)


### `Accounts.setMethodOptions(options)`

Set the options that to pass to the server when making future login method calls. Server-side code can access these options by calling `Accounts.getMethodOptions()`. These options allow client-side code to communicate user intent (and other information that the new accounts API supports) when using legacy login handlers. The `options` object has the same form as the one passed to `Accounts.login(options)` and `Accounts.createUser(options)`. In particular, note that `options.treatAs` can be used to communicate the user's intent.

Example usage:

 ```js
Accounts.setMethodOptions({ treatAs: 'createUser', ... });
Meteor.loginWithGoogle(); // Will *not* login if the user already exists.
```

## Server-side

### `Accounts.getMethodOptions()`

Returns the last options object passed to `Accounts.setMethodOptions(options)` on the client.

### `Accounts.addAlias(idOfAliasUser)`

Makes the user with specified id into an alias user for the current user. That means that if a login handler returns an id of `idOfAliasUser`, the login will proceed as though it had returned the current user's id. Alias users can be used to allow a user to login using multiple login services and even multiple accounts on the same service. They can also be used to identify existing users which should be merged. This fails if there is no current user or if the requested alias user is already an alias user for some other user.

### `Accounts.removeAlias(idOfAliasUser)`

Fails if the user with the specified id is not an alias user for the currently logged in user or if there is no current user. Otherwise, makes the specified user no longer an alias user.


# Implementation Ideas

## Method Options

1. Before calling `Meteor.loginWith*`, `createUser`, or other login methods, the client specifies the user's intent by calling `Accounts.setMethodOptions({ treatAs: methodName, ... })`.
2. `Accounts.setMethodOptions()` stores the specified options somewhere that they will survive until `Accounts._callLoginMethod()` is called. Possibilities include localStorage or on the server.
3. We change the client's `Accounts._callLoginMethod()` to add the current method options as a method argument.
4. We change the server's `Accounts._loginMethod()` and the builtin `login` method to remove that argument and attach it to the `DDP._CurrentInvocation.get()` object before invoking the real method.
5. We add `Accounts.getMethodOptions()` to get the options from the `DDP._CurrentInvocation.get()` object.
6. We change `Accounts.insertUserDoc()` to or other server-side accounts code to retrieve the options using `Accounts.getMethodOptions()` and behave appropriately.

## Alias Accounts

After a login handler returns the user id of the matching user, we check to see whether that user has an `_aliasFor` property. If it does, we use that property's value as the real user id from then on. `Accounts.AddAlias(idOfAliasUser)` and `Accounts.removeAlias()` manage the `_aliasFor` property and perform safety checks to avoid developers accidentally introducing security vulnerabilities.
