This wiki does not cover how to create an icon pack, because that's not really related to the dashboard. 

You can find useful info here:

* [http://forum.xda-developers.com/showthread.php?t=2291008](http://forum.xda-developers.com/showthread.php?t=2291008)
* [http://forum.xda-developers.com/showthread.php?t=2668234](http://forum.xda-developers.com/showthread.php?t=2668234)
* [http://forum.xda-developers.com/showthread.php?t=2399426](http://forum.xda-developers.com/showthread.php?t=2399426)

Hope it helps.

Additionally, be sure to keep your xmls (`appfilter.xml`, `drawable.xml`, etc.) in these two folders:
* `app/src/main/assets/`
* `app/src/main/res/xml/`

They can be exactly the same. It's just that some launchers might read them from one folder or the other.

And if you want to also support Smart Launcher, follow the [guide in this link](https://github.com/jahirfiquitiva/Blueprint/wiki/Adding-support-for-Smart-Launcher)