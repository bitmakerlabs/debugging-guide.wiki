If you'd like to do some serious work on this guide, you may find it easier to work on your computer with a nice markdown editor.


Here's a few suggestions:

- clone the wiki repo to your local dev computer

```
$ git clone git@github.com:bitmakerlabs/debugging-guide.wiki.git
```

- install the gollum gem:

```
$ gem install gollum
```

```
$ gem install guard
```

Run gollum:

```
$ gollum
```

You'll find that only commited changes show up in your browser. In order to always see your edits as you make them, setup Gollum Guard with Livereload:

```
gem install guard guard-livereload
```

And install the (livereload extension)[https://chrome.google.com/webstore/detail/livereload/jnihajbhpnppcggbcgedagnkighmdlei]


 *(source: using these instructions)[https://gist.github.com/markmoser/f668ed9fb7fd63c5c0453cd39fcb9530])*

