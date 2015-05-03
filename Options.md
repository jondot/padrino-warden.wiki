Below is a list of possible configuration options and their default values for padrino-warden:

Option | Default value | Notes
----|------|----
:sessions | true | disabling this will render padrino-warden useless but I trust you know what you are doing
:auth_success_path | '/' | the path to which the user will be redirected upon authentication success
:auth_failure_path | '/' | the path to which the user will be redirected upon authentication failure
:auth_use_referrer | false | set this to true to redirect a user back to an action protected by `login`/`authenticate` after successful login
:auth_success_message | "You have logged in successfully." | Message to display after authentication success
:auth_error_message | "You have provided invalid credentials." | Message to display after authentication error
:deauth_success_message | "You have logged out successfully." | Message to display after deauthentication success
:auth_login_template | 'sessions/login' | Which template to use
:auth_login_path | 'sessions/login' | 
:auth_unauthenticated_path | '/unauthenticated' |
:auth_logout_path | 'sessions/logout' |
:auth_login_layout | true | 
:auth_use_oauth | false | 
:default_strategies | [:password] |
:warden_failure_app | app  |
:warden_default_scope | :session |