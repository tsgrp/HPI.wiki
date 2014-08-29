## Setting up Sublime Linter for Sublime 
_this is optional but recommended_

In order to show lint errors directly in your editor while you type, you should install a sublime package called _sublime linter_ [See Here](http://sublimelinter.readthedocs.org/en/latest/). This plugin will look at our HPI lint settings .jshintrc and properly replicate all the jshint errors we wish to see and suppress those we have deemed safe to ignore.

Prereqs: 
* Sublime Text 3
* Package Control [https://sublime.wbond.net/installation](https://sublime.wbond.net/installation)
* JSHint on your path `npm install -g jshint`

Installation:
* Open Sublime 3
* `Ctrl-Shift-P` (to open context menu) and type to autocomplete `package control install package`
* When prompted find `SublimeLinter` and install
* `Ctrl-Shift-P` again and install `SublimeLinter-jshint`
* Restart Sublime Text and Load a file with a lintable error in it!