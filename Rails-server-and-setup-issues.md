If your application doesn't start when you type `rails server` on your command line, check the message and following the appropriate guide.

### Problem

You see:

```
Usage:
  rails new APP_PATH [options]

Options:
  etc...

```

#### Solution

You are not in the app folder. Change into the app folder and try again.

### Problem

```
cannot load such file -- bundler/setup (LoadError)
```

#### Solution

```
$ gem install bundler
```

### Problem

```
Could not find <gem name> in any of the sources
Run `bundle install` to install missing gems.
```

#### Solution

```
$ bundle install
```


