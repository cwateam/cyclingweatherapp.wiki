Cyclingweatherapp uses three different branches: development, staging and master. Each branch has its own virtual server running it. Feature branches should be first merged to development branch and generally all changes should be done first on development branch. Development branch can be used to test new things. If additions work well on development branch they can be merged to staging branch that runs in production environment. Only if the changes work on staging and are approved they should be moved to the master that should always have a stable version.

Staging is on port 81. For example cyclingweatherapp.me:81  
Development is on port 82.

Testing: The automatic tests should be run before adding anything to the main branches. Tests for ruby are run from terminal in the `/cwa` folder using `rspec spec`. Tests for javascript are run with `rake jasmine:ci`.

