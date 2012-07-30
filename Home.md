Welcome to the forma-clj wiki!

# Installation

## Cake and Clojure

The first thing you'll need to run forma-clj is [cake](https://github.com/ninjudd/cake), a self-styled "tasty build tool for Clojure". Follow the instructions at the github page to get started.

## Emacs

To get started on OS X, as I believe we all are, go ahead and [download emacs](http://emacsformacosx.com/). Before opening it up, delete `~/.emacs` and `~/.emacs.d/`, then run

    git clone https://github.com/whizbangsystems/emacs-starter-kit ~/.emacs.d

to get yourself a copy of the Whizbang emacs starter kit, tweaked for Clojure.

Once that's done, open up emacs, and run `M-x package-list-packages`. (The whizbang kit binds the meta key to `Command` on the mac.) Install the following packages by hitting `i` next to them. When you're done, hit `x` to install everything. If you get failures, please update the documentation to describe what you did to get around them! Once this is done, quit emacs with `C-c C-z`, and reboot for utter happiness.

*  browse-kill-ring  1.3.1       installed  Interactively insert items from kill-ring
*  clojure-mode      1.8.1       installed  Major mode for Clojure code
*  ecb               2.40        installed  Emacs Code Browser
*  find-file-in-project 2.1      installed  Find files in a project quickly.
*  gist              0.5         installed  Emacs integration for gist.github.com
*  idle-highlight    1.0         installed  Highlight the word the point is on
*  inf-ruby          2.1         installed  Run a ruby process in a buffer
*  magit             1.0.0       installed  Control Git from Emacs.
*  org               20110421    installed  Outline-based notes management and organizer
*  ruby-mode         1.1         installed  Major mode for editing Ruby files
*  slime             20100404.1  installed  Superior Lisp Interaction Mode for Emacs
*  slime-repl        20100404    installed  Read-Eval-Print Loop written in Emacs Lisp
*  swank-clojure     1.1.0       installed  Slime adapter for clojure
*  textmate          1           installed  TextMate minor mode for Emacs
*  textmate-to-yas   0.13        installed  Import Textmate macros into yasnippet syntax
*  yaml-mode         0.0.5       installed  Major mode for editing YAML files
*  yasnippet-bundle  0.6.1       installed  Yet another snippet extension (Auto compiled bundle)
