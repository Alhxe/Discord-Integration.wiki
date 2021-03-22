Allows users to register with AuthMe or with DILogin. If you decide to register with DILogin, you will create a random password for the AuthMe registration, otherwise, the user can later link their AuthMe account with DILogin.

For the login, the user can always do it from AuthMe or if they have linked their account with Discord, they can do it through the DILogin system.

## Instructions
You just have to follow these instructions for DILogin to work properly with AuthMe:

1. In the Authme language file, change the content of `register_request` to `&3Please, register to the server with the command: /register <password> <ConfirmPassword> or /diregister <discord_id>`
and
`login_request: '&cPlease, login with the command: /login <password> or with Discord if you have linked the account.'`

2. Allow command "diregister" on authme config file.
![](https://i.imgur.com/IlD39Xr.png)
3. Edit lang.yml of dilogin `register_success: register_success: 'This account has been successfully linked with %discriminated_discord_name%. The password generated is %authme_password%.'`
