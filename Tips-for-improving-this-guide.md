If you'd like to do some serious work on this guide, you may find it easier to work on your computer with a nice markdown editor.

Here's a few suggestions:

1. Clone the debugging guide wiki repo to your local dev computer:
<br><br>
```
$ git clone git@github.com:bitmakerlabs/debugging-guide.wiki.git
```
<br><br>
1. install the gollum gem:
<br><br>
```
$ gem install gollum
```
<br><br>
- You'll find that only **commited** changes show up in your browser. In order to always see your edits as you make them, setup Gollum Guard with Livereload:
<br><br>
```
$ gem install guard guard-livereload
```
<br><br>
And install the [livereload extension](https://chrome.google.com/webstore/detail/livereload/jnihajbhpnppcggbcgedagnkighmdlei).
<br><br>
- Open a terminal, change into the wiki folder, and run gollum:
<br><br>
```
$ gollum
```
<br><br>
- Open a second terminal, change into the wiki folder, and run guard:
<br><br>
```
$ guard
```
<br><br>
- With both `gollum` and `guard` running, click the livereload icon extension to activate it. You should see the little dot in the centre of the icon fill in. Now when you make a change, guard will commit the change and reload your browser.
<br><br>
- You'll notice that gollum locally doesn't look exactly like gollum on github. This is okay. One thing you may want to do is disable the sidebar while you're working on it. To do this, just rename it:
<br><br>
```
$ mv _Sidebar.md temp_Sidebar.md
```
<br><br>
When you're finsihed working, make sure you rename the sidebar back to the usually name:
<br><br>
```
$ mv temp_Sidebar.md _Sidebar.md
```
<br><br>

## Tips

#### Directories

I haven't been able to get directories working nicely with the Github wiki. Gollum supports this, but the Github wiki doesn't seem to (at least easily).

#### Starting Menu

If you update the starting menu, it needs to be updated in three places:

- [https://github.com/bitmakerlabs/debugging-guide]()
- [https://github.com/bitmakerlabs/debugging-guide/wiki]()
- [https://github.com/bitmakerlabs/debugging-guide/wiki/Bitmaker-Guide-To-Fixing-Bugs]()

