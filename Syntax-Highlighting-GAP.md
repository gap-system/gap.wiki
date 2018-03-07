There are extensions for many text editors or other programs to provide syntax highlighting for GAP. These syntax highlighters are not in general provided by GAP itself, but in separate packages. The following list provides links to packages we have been made aware of. They are provided as-is and we unfortunately cannot provide support for either of the packages. If you encounter problems, please contact the respective author.

Text Editors
============

* [Atom](https://atom.io/): The `language-gap` package, source available from https://github.com/ChrisJefferson/language-gap (automatically converted from https://github.com/dhowden/gap-tmbundle )
* [BBEdit](http://www.barebones.com/products/bbedit/): Download the [language module](https://github.com/fingolfin/bbedit-addons/blob/master/Language%20Modules/GAPLanguageModule.plist) and place it into `~/Library/Application Support/BBEdit/Language Modules/`
* [GNU Emacs](https://www.gnu.org/software/emacs/): A full `gap-mode` https://bitbucket.org/gvol/gap-mode with some support for `HPC-GAP` as well.
* [Textmate](https://macromates.com/): Download from https://github.com/dhowden/gap-tmbundle . We have seen (but not verified) claims that this code will also work for [Sublime Text](https://www.sublimetext.com/)
* [TextWrangler](http://www.barebones.com/products/textwrangler/): Download the [language module](https://github.com/fingolfin/bbedit-addons/blob/master/Language%20Modules/GAPLanguageModule.plist) and place it into `~/Library/Application Support/TextWrangler/Language Modules/`
* [vim](http://www.vim.org/): see ["Editor Support"](http://www.gap-system.org/Manuals/doc/ref/chap6.html#X7B67FF1E87FE67D1) in the GAP Reference Manual

Web Highlighters
================

* pygments : Distributed by default with pygments
* rouge : Not yet implemented. Help wanted!
* codemirror: This is used in Jupyter. @markuspf made a [very basic highlighter](https://github.com/markuspf/codemirror/tree/add-gap-language). The pull request has been ignored, and help to improve it is direly needed.