There are auto deploys from branches master, staging and development. We use [Capistrano](https://github.com/capistrano/rails/) for auto deploys.

When someone pushes a new commit to branch master, staging or development [travis](https://travis-ci.org/) starts to build new version. Capistrano is set to be run ([.travis.yml](https://github.com/cwateam/cyclingweatherapp/blob/master/.travis.yml)) when Travis builds some of these branches successfully and tests passes.

Capistrano deploys master branch to production, staging to staging and development to development. You can find server configs for these stages from ending of [nginx config](https://github.com/cwateam/cyclingweatherapp/wiki/Nginx-configuration-example).

There are two places where to configure deployments: [/cwa/config/deploy.rb](https://github.com/cwateam/cyclingweatherapp/blob/master/cwa/config/deploy.rb) and [/cwa/config/deploy/](https://github.com/cwateam/cyclingweatherapp/tree/master/cwa/config/deploy).