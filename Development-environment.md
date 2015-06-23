The backend of the project is made with Ruby on Rails, with AngularJS in the front. In addition, you will need git for revision control.  

* git
* Ruby
* Rails
* Node.js
* Bower


## Git, Rails and Ruby
TODO This doesn't work yet; FIX
sudo apt-get install git libffi-dev
git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
echo 'export PATH="$HOME/.rbenv/bin:$HOME/.rbenv/shims:$PATH"' >> ~/.bash_profile
echo 'export PATH="$HOME/.rbenv/bin:$HOME/.rbenv/shims:$PATH"' >> ~/.bashrc
echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
echo 'eval "$(rbenv init -)"' >> ~/.bashrc
source ~/.bashrc
git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
rbenv install 2.2.0
rbenv global 2.2.0

echo 'gem: --no-ri --no-rdoc' >> ~/.gemrc
gem install rdoc
gem install bundler
gem install rake 
rbenv rehash
gem install rails
rbenv rehash