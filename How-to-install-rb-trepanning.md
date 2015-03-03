How to install rb-trepanning
============================

Check out the [Patches to Ruby 2.x and 1.9 to support beautiful debugging](https://sourceforge.net/projects/ruby-debugger-runtime/) project to see if
there is already a package made for your OS.

Many people use [rvm](http://rvm.io/) to allow multiple versions of Ruby
and gems to coexist.

If you have *rvm* installed and want to try several steps in one shot,
then run:

```console
$ bash <<( curl 'https://sourceforge.net/p/ruby-debugger-runtime/code/ci/master/tree/patches/scripts/patch-ruby.sh?format=raw-tf')
$ rvm use ruby-2.1.5-debugger
$ gem install trepanning
```

If you want ansi-terminal colorized source code output, also install
gems `term-ansicolor` and `coderay`.

Try it!
-------

```console
$ trepan irb
-- (/usr/local/bin/irb:9)
require “irb” (trepan): # try: “help” or “quit” or EOF to leave
```

Wasn’t that easy?
