# End-User Stories

To avoid a lot of repetition, I'm structuring the stories in terms of the behavior various end-user actions should have in various end-user states. First I'll describe the states and the actions available from them, and then I'll describe the behavior of the actions themselves.

## End-user States

### Logged Out

The user is not logged in to any account. This state does not exist in apps that automatically log users in to guest accounts. In this state the app provides some subset of the following actions: 
* Sign In with Service X
* Sign Up with Service X
* Sign In/Up with Service X
* Sign In as Guest. 

### Guest

The user is logged in to an account that was created for him but he has not yet established a way to sign in to that account from another browser profile (i.e. he has not yet "signed up"). As a result, the app provides some subset of the following actions: 
* Sign In with Service X
* Sign Up with Service X
* Sign In/Up with Service X
* Delete Account
* Merge Account Associated with Service X. 

#### Guest without Data

A substate of Guest where the user has not associated any data with the account.

#### Guest with Data

A substate of Guest where the user has associated some data with the account.

### Signed Up

The user is logged in to an account that he is able to sign in to from another browser profile. As a result, and app provides some subset of the following actions:
* Add Service X
* Remove Service X
* Sign Out
* Delete Account
* Switch User with Service X
* Merge Account Associated with Service X. 

If there are multiple login services, the app probably won't provide Switch User with Service X, opting instead to have the user first choose Sign Out, and then Sign In/Up with Service X. If there is only one login service, the app won't provide Add Service X and Remove Service X but is more likely to provide a Switch User option. Also, the app will not provide the Add Service X option for services that are already associated with the account, nor will it provide the Delete Service X option for services that are not associated with the account. It will also not provide any Delete Service X option if there is only one service associated with the account.

## End-user Stories

### Sign In with Service X

If the user is currently a Guest with Data, he is asked to confirm that he wants to delete his guest account before continuing. If he does not confirm, his state remains unchanged. If he does confirm or he is not a Guest with Data, the app gathers credentials for service X either automatically (e.g. with an OAuth service), or directly from the user. If the credentials don't match an existing account, the user's state remains unchanged and the user sees an "sign in failed" error message. If the credentials do match an existing account, the user is logged in to the matching account, and if the user was a Guest, his guest account is deleted.

### Sign Up with Service X

The app gathers credentials to support future sign in using service X along with any other information the app requires on sign up. If the credentials match an existing account, the user's state remains unchanged and the app displays a "user already has an account" error message and gives the Merge Account Associated with Service X option if that story is supported. If the credentials do not match an existing account, the user's state is changed to Signed Up (if it wasn't already), and the user is able now able to sign in to the same account using Service X.

### Sign In/Up with Service X

An app should only provide this option when the user can only use one login service. When this option is selected, the app gathers credentials for service X either automatically (e.g. with an OAuth service), or directly from the user. If the credentials do not match an existing account, the app gathers any additional information needed to sign up, the user's state is changed to Signed Up (if it wasn't already), and the user is able now able to sign in to the same account using Service X. If the credentials do match an existing account, and the user is not a Guest with Data, the user is logged in to the matching account. If the credentials do match an existing account, and the user is a Guest with Data, the app provides some subset of the following actions: Delete Guest Account And Then Sign In with Service X, Merge Account Associated with Service X, Cancel.

### Sign In as Guest

A new account is created and the user is logged into it. The user can only access it from his current browser profile. The user's state becomes Guest without Data.

### Delete Account

The user is logged out and his account is deleted. His new state becomes Logged Out.

### Sign Out

The user is logged out of his account (but his account remains). His new state becomes Logged Out.

### Switch User with Service X

This is equivalent to Sign In with Service X, but is only available when the user is in the Signed Up state.

### Merge Account Associated with Service X

The app gathers credentials for service X either automatically (e.g. with an OAuth service), or directly from the user. If the credentials don't match an existing account, the user's state remains unchanged and the user sees an "no such account" error message. If the credentials do match an existing account, the user's current account and the existing account are merged in an app-specific manner (potentially with user input), the user is logged in to the merged account, and as a result his state is Signed Up.

### Add Service X

This is equivalent to Sign Up with Service X, but is only available when the user is in the Signed Up state.

### Remove Service X

The user becomes unable to login to his current account using service X.

## @zimme's take on Logging In with @brettle's comments

A user is logging in with any type of account which doesn't exists. Login should fail. [_Agreed. --@brettle_]

If login attempt was non-oauth, user should be redirected to signup page. [_I have no problem with some apps doing this but I think it is app dependent. The user might have an account but have forgotten which service they use to login to the app. In that case it would be better to present the with other Sign In with X options.  --@brettle_]

If login attempt was oauth, a new account should be created with oauth provider. [_I disagree. If the user just forgot which service they use to login to the app, this will result in them having multiple accounts. This is why I distinguish between Sign In with X and Sign Up with X above. --@brettle_]

## Already Logged In

# Developer Stories

Scenarios of developers use of the package's API.

## Logging In

## Already Logged In

---
# Old

## User is not already logged in

The user is not already logged in and is logging in with an account which may or may not exists yet.

### User is logging in with non-oauth service (password, passwordless, etc.)

If a matching account exists, the user is logged in to that account. If no matching account exists and the user wants to create one, one is created.

### User is logging in with oauth service (facebook, google, github, linkedin, weibo, etc.)

(Same as above)

If a matching account exists, the user is logged in to that account. If no matching account exists and the user wants to create one, one is created.

## User is already logged in

The user is already logged in with an existing account and are trying to login with the same account or another provider which may or may not have been added to an existing account.

### User is logging in with non-oauth service (password, passwordless, etc.)

If no matching account exists, the service is added to user's account (if possible) and the login is considered successful.

If the user's account matches the login, the service info on the account is updated as it would be if they weren't already logged in.

If the another user's account matches the login, the login fails with an error that can be used to tell the user that they need to logout to switch accounts.

### User is logging in with oauth service (facebook, google, github, linkedin, weibo, etc.)

(Same as above)

If no matching account exists, the service is added to user's account and the login is considered successful.

If the user's account matches the login, the service info on the account is updated as it would be if they weren't already logged in.

I another user's account matches the login, the login fails with an error that can be used to tell the user that they need to logout to switch accounts.