**!!Never commit .env!!**

###How env variables work in this project###

[dotenv](https://github.com/bkeepers/dotenv) is used for handling and serving env variables. In brief dotenv translates lines from .env-file to ENV:s.

Environment variables are stored in files `.env` and `config/.env_enc_travis`. dotenv reads former and latter contains env:s in encoded form to be passed to [Travis](https://travis-ci.org/) and deployment server. There's no need to configure env:s in Travis or deployment server separately. Just make sure that `config/.env_enc_travis` contains latest version of env:s used in the project.

###How to get env:s in development environment###

Use command `openssl aes-256-cbc -k "encryption-password" -in config/.env_enc_travis -d -a -out .env` or get .env from google drives folder cwa secrets.

.evn should be placed in apps root (there's Gemfile in that folder fe).

###How to update env:s###

When latest version is in `.env`-file in projects root please use command `openssl aes-256-cbc -k "encryption-password" -in .env -out config/.env_enc_travis -a`, commit and push and that's it. Remember to update .env in google drive folder cwa secrets also. Please notice that the same encryption-password is used for deployment ssh-key encryption ([Deployment instructions: adding new private ssh key for auto deploys](https://github.com/cwateam/cyclingweatherapp/wiki/Deployment-instructions#adding-new-private-ssh-key-for-auto-deploys)). Also it would be good to hint other developers about changed env:s..

**!!Never commit .env!!**