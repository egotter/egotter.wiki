Install ruby 2.5.3:

```
wget http://cache.ruby-lang.org/pub/ruby/2.5/ruby-2.5.3.tar.gz
tar xvfz ruby-2.5.3.tar.gz
cd ruby-2.5.3
./configure && make && sudo make install
```

Install bundler:

```
gem install bundler --no-ri --no-rdoc -v 1.17.3
```