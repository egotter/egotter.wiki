Install ruby 2.5.6:

```
wget http://cache.ruby-lang.org/pub/ruby/2.5/ruby-2.5.6.tar.gz
tar xvfz ruby-2.5.6.tar.gz
cd ruby-2.5.6
./configure && make && sudo make install
```

Install bundler:

```
sudo gem install bundler --no-ri --no-rdoc -v 1.17.3
```

If something happens, run this command.

```
head -n1 $(which bundle)
```

https://github.com/bundler/bundler/issues/4260

Install gems:

```
bundle install --path .bundle --without test development
```