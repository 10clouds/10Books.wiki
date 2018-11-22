### Requirements
* Google OAuth credentials (PRs for other auth methods are welcome)
* SMTP server
* PostgreSQL database
* Docker

Step 1: Setup Google OAuth credentials
Go to https://console.cloud.google.com/apis/credentials and add new OAuth client ID with following info:

Application type: `Web application`
Authorized JavaScript origins: `YOUR_HOSTNAME`
Authorized redirect URIs: `YOUR_HOSTNAME/auth/google/callback`