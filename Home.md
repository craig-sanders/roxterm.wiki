
* Home page: [http://roxterm.sourceforge.net/](http://roxterm.sourceforge.net/)
* Imported from: git://git.code.sf.net/p/roxterm/code
* Author's github account: [https://github.com/realh](https://github.com/realh)
* [Death of ROXTerm](https://sourceforge.net/p/roxterm/discussion/422638/thread/60da6975/) (due to [Bug#125: "gtk 3.20 broke geometry of window"](https://sourceforge.net/p/roxterm/bugs/125/))
 
 I work around this bug by specifying --geometry in pixels when launching Roxterm.  e.g., on my 27" 1440p monitor (using Monospace Regular 16), I launch an 80x51 terminal with `roxterm --geometry 1015x1342`.  I also don't use File->New Window or Shift-Ctrl-N to open a new window, I use the launcher I created in my xfce4-panel.
 
 To find the right geometry numbers for your preferences, adjust the window size however you like, run `xwininfo  | grep geometry` and click in the terminal window.


Apart from this bug, Roxterm is still the best terminal available for linux...it's a shame it's been discontinued, and also a shame that it's no longer in Debian (I'll have to maintain my own repo so I can install it whenever I build a new machine).
