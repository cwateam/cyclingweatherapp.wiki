### Add new user if needed

Login as root.

`adduser deployer`

### Install RVM, Ruby and Rails (single-user install for deployer)

[source](https://www.digitalocean.com/community/tutorials/how-to-install-ruby-on-rails-on-an-debian-7-0-wheezy-vps-using-rvm)

Login as deployer.

Make sure repositories are up-to-date:
`sudo apt-get update`

RVM will be installed from the project's website.

*Make sure you are doing this as deployer, not as root.*

Install RVM, Ruby, and Rails in a single command: `\curl -L https://get.rvm.io | bash -s stable --rails`

Will take awhile..

Make our environment aware of the new RVM installation: `source ~/.rvm/scripts/rvm`

### Install Passenger and Nginx

[source](https://www.linode.com/docs/websites/ror/ruby-on-rails-with-nginx-on-debian-7-wheezy)