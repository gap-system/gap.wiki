There are extensions for many text editors or other programs to provide syntax highlighting for GAP. These syntax highlighters are not in general provided by GAP itself, but in separate packages.

Text Editors
============

* Textmate : Download from https://github.com/dhowden/gap-tmbundle
* Sublime text : Download textmate package from https://github.com/dhowden/gap-tmbundle
* Atom : The `language-gap` package, source available from https://github.com/ChrisJefferson/language-gap (automatically converted from https://github.com/dhowden/gap-tmbundle )
* Emacs : A full `gap-mode` https://bitbucket.org/gvol/gap-mode with some support for `HPC-GAP` as well.
* BBEdit: Download the [language module](https://github.com/fingolfin/bbedit-addons/blob/master/Language%20Modules/GAPLanguageModule.plist) and place it into `~/Library/Application Support/BBEdit/Language Modules/`
* TextWrangler: Download the [language module](https://github.com/fingolfin/bbedit-addons/blob/master/Language%20Modules/GAPLanguageModule.plist) and place it into `~/Library/Application Support/TextWrangler/Language Modules/`

Web Highlighters
================

* pygments : Distributed by default with pygments
* rouge : Not yet implemented. Help wanted!
* codemirror: This is used in Jupyter. @markuspf made a [very basic highlighter](https://github.com/markuspf/codemirror/tree/add-gap-language). The pull request has been ignored, and help to improve it is direly needed.