There are auto deploys from branches master, staging and development. We use [Capistrano](https://github.com/capistrano/capistrano) for auto deploys.

When someone pushes a new commit to branch master, staging or development - [travis](https://travis-ci.org/) starts to build new version. Capistrano is set to be run ([.travis.yml](https://github.com/cwateam/cyclingweatherapp/blob/master/.travis.yml)) when Travis builds some of these branches successfully and tests passes.

Capistrano deploys master branch to production, staging to staging and development to development. You can find server configs for these stages from ending of [nginx config](https://github.com/cwateam/cyclingweatherapp/wiki/Nginx-configuration-example).

**There are two places where to configure deployments:** [/cwa/config/deploy.rb](https://github.com/cwateam/cyclingweatherapp/blob/master/cwa/config/deploy.rb) and [/cwa/config/deploy/](https://github.com/cwateam/cyclingweatherapp/tree/master/cwa/config/deploy). These four .rb files are commented so that configuring should be possible. Capistranos [configuration documentation](http://capistranorb.com/documentation/getting-started/configuration/) could be also helpful.

**Deployment server ip - and user configurations are set via [env:s](https://github.com/cwateam/cyclingweatherapp/wiki/Environment-variables).** 

Documentation regarding Capistranos role -and server based syntax: [http://capistranorb.com/documentation/getting-started/preparing-your-application/](http://capistranorb.com/documentation/getting-started/preparing-your-application/)

Because we use Capistrano with Travis builds, we need to give Travis some private ssh key so that Capistrano is able to run commands in deployment server via ssh. That private encoded (aes 256 cbc) ssh key should be in file [/cwa/config/deploy_id_rsa_enc_travis](https://github.com/cwateam/cyclingweatherapp/blob/master/cwa/config/deploy_id_rsa_enc_travis)

### Adding new private ssh key for auto deploys

[source](https://cowbell-labs.com/2014-03-06-capistrano-deploys-from-travis.html)

**If you change deployment server and you don't know public key from ssh key pair in use you need to do this.**

**If you have public key from ssh key pair in use, just put that key in a new server.**

Go to your local repo root.

`cd cwa`

Install Travis CLI tool `gem install travis`

Authenticate to your account `travis login`

Do next step only if you do not know encryption-password used before.

Encrypt password and add it to .travis.yml file `travis encrypt DEPLOY_KEY="encryption-password" --add`

Now, if you don't have any, generate new ssh key pair **without passphrase** to be used in deployment.

Copy private key to your private repos directory /cwa.

For next step you have to be in your local repos directory /cwa.

Encrypt private_key private RSA key file, that will be used for deploy `openssl aes-256-cbc -k "encryption-password" -in private_key -out config/deploy_id_rsa_enc_travis -a`

**Remember to delete your private_key - file from the local repo. You don't want that file to be public information...**

Add public key to users deployer accepted keys in deployment server.