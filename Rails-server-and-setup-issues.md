If your application doesn't start when you type `rails server` on your command line, check the message and following the appropriate guide.

## Problem: Not in proper folder

If you see:

```
Usage:
  rails new APP_PATH [options]

Options:
  etc...

```

#### Solution: change into app folder

You are not in the app folder. Change into the app folder and try again.

## Problem: `cannot load such file`

If you see:

```
cannot load such file -- bundler/setup (LoadError)
```

#### Solution: install bundler

```
$ gem install bundler
```

## Problem: Run `bundle install`

If you see:

```
Could not find <gem name> in any of the sources
Run `bundle install` to install missing gems.
```

#### Solution: install necessary gems

```
$ bundle install
```

## Problem: `An error occured while installing json`

```
Gem::Ext::BuildError: ERROR: Failed to build gem native extension.
...(error messages)...
An error occurred while installing json (1.8.3), and Bundler cannot continue.
Make sure that `gem install json -v '1.8.3'` succeeds before bundling.
```

#### Solution: Switch to a ruby 2.3 version

Try using a ruby 2.3.X version.

First check to see if you have a 2.3.X version installed:

```
rbenv versions
```

Will list out the versions of ruby you currently have installed. 

You'll see a list like so:

```
  system
  2.3.1
* 2.4.0
  2.4.1
```

If you see 2.3.1 or 2.3.3 in the list, then skip this installation step, otherwise install 2.3.3:

```
rbenv install 2.3.3
```

Now switch to either 2.3.3 or 2.3.1:

```
rbenv local 2.3.3
```

Try running bundle install now:

```
bundle install
```


