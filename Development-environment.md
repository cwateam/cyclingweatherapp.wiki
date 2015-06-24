# Development environment

The backend of the project is made with Ruby on Rails, with AngularJS in the front. In addition, you will need git for revision control.  

Required technologies include 
* git
* Ruby
* Rails
* Node.js
* Bower

## Installation instructions (Ubuntu 14.04)

## Git, Rails and Ruby
```shell
sudo apt-get install git libffi-dev  
git clone https://github.com/sstephenson/rbenv.git ~/.rbenv  
echo 'export PATH="$HOME/.rbenv/bin:$HOME/.rbenv/shims:$PATH"' >> ~/.bash_profile  
echo 'export PATH="$HOME/.rbenv/bin:$HOME/.rbenv/shims:$PATH"' >> ~/.bashrc  
echo 'eval "$(rbenv init -)"' >> ~/.bash_profile  
echo 'eval "$(rbenv init -)"' >> ~/.bashrc  
source ~/.bashrc  
git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build  
# If the process hangs or fails at the following, open a new terminal or restart your computer and try again  
rbenv install 2.2.0  
rbenv global 2.2.0  

echo 'gem: --no-ri --no-rdoc' >> ~/.gemrc  
gem install rdoc  
gem install bundler  
gem install rake  
rbenv rehash  
gem install rails  
rbenv rehash  
```