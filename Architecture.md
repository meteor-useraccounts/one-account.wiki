# End-User Stories

Scenarios of users logging into the application with multiple account service providers.

## Logging In

A user is logging in with a non-oauth account which doesn't exist. Login should fail.

A user is logging in with an oauth account which doesn't exist. Login should fail.

A user is logging in with any type of account which doesn't exists. Login should fail.
If login attempt was non-oauth, user should be redirected to signup page.
If login attempt was oauth, a new account should be created with oauth provider.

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