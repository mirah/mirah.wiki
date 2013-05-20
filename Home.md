<center><img src="http://i.minus.com/imc8fs.png"/></center>

The Mirah Programming Language
==============================

Mirah is a new way of looking at JVM languages. In attempting to build a replacement for Java, we have followed a few guiding principals:

* No runtime library

Mirah does not impose any jar files upon you. YOU decide what your application's dependencies should be.

* Clean, simple syntax

We have borrowed heavily from Ruby, but added static typing and minor syntax changes to support the JVM's type system. The result is pleasing to the eye, but as powerful as Java.

* Metaprogramming and macros

Mirah supports various mechanisms for compile-time metaprogramming and macros. Much of the "open class" feel of dynamic languages is possible in Mirah.

* No performance penalty

Because Mirah directly targets the JVM's type system and JVM bytecode, it performs exactly as well as Java.

Read more about Mirah's specific language features [[here|Features]].

Getting Started
===============

There's a few ways to get your hands on Mirah.

* Download a Mirah distribution here: <https://github.com/mirah/mirah/downloads>

* If you're using JRuby, `gem install mirah`

* For maven users, see the sample project here: <https://github.com/mirah/mirah/tree/master/examples/maven>

Test it out by running:

`mirah -e 'puts "Hello, Mirah!"'`

Then, get your hands dirty by reading through our [[tutorials|Tutorials]] page or by checking out the [examples](https://github.com/mirah/mirah/tree/master/examples) directory in our GitHib repository.

When you're ready to tackle more advanced topics, read through the pages covering [[generics|Generics]] and [[macros|Macros]].

Contributing
============

For more information on contributing to the Mirah project, see our [[Contributing & Commit Access]] page.

Wiki
====

The Mirah.org site and Mirah.org wiki are actually written in Mirah and deployed to Google AppEngine. Check out the wiki source here: <https://github.com/mirah/mirah/tree/master/examples/wiki>

About the Name
==============

The word "mirah" means "ruby" in Javanese, the language of the island of Java. Get it? "Ruby" in "Java"?

Rubyconf 2009 Presentation
==========================

<http://confreaks.net/videos/196-rubyconf2009-ruby-mutants>

<!--<embed src='http://rubyconf2009.confreaks.com/player.swf' height='285' width='480' allowscriptaccess='always' allowfullscreen='true' allownetworking="all" flashvars="file=http://confreaks.net/system/assets/datas/430/original/21-nov-2009-14-10-ruby-mutants-charles-nutter-small.mp4&amp;image=http://confreaks.net/system/videos/images/196/preview/21-nov-2009-14-10-ruby-mutants-charles-nutter-preview.png?1284077787&amp;plugins=viral-2&amp;viral.allowmenu=true">-->

<video id="html5-player" style="width:480px;height:285px" controls poster="http://confreaks.net/system/videos/images/196/preview/21-nov-2009-14-10-ruby-mutants-charles-nutter-preview.png?1284077787">
<source src="http://confreaks.net/system/assets/datas/430/original/21-nov-2009-14-10-ruby-mutants-charles-nutter-small.mp4">
</video>

Please join the discussion on the Mirah [mailing lists][2] or stop in to the #mirah IRC channel on \FreeNode.

  [1]: http://min.us/lmcsUw
  [2]: http://groups.google.com/group/mirah/