Mirah is inspired by Ruby, but it is a different language. It has a different parser. While we've worked to support most of Ruby's handy syntactical structures, the parser doesn't support quite a few. Also, as a static language, Mirah's metaprogramming gymnastic abilities are not as flexible as Ruby, and look a bit different.

# Object Model

The trickiest thing about coming to Mirah from Ruby is that Mirah uses the JVM's object model, which has all sorts of interesting implications. One of them is that classes are *not* objects. Mirah pretends that they are objects for some syntax constructions, but if you start getting into using inheritance and class methods, they may not work as you expect.

# Syntax

## case expressions

In Ruby you can write

```ruby
case thing
when :foo, :bar
  puts "foo or bar"
when 1, 2, 4..8
  puts "a num"
when String  
  puts "stringy"
else
  puts "something else"
end
```

Mirah doesn't currently support case expressions, though there's an issue for it https://github.com/mirah/mirah-parser/issues/6


## destructured assignment


Mirah doesn't support destructured assignment, but I think it would be awesome to. It's also guarded by a parser limitation.

Destructured assignment is where have a pattern of variables on the left side of the assignment, that matches the structure on the right. Ruby then figures out which right hand side things go in which left hand side variables.

Ruby's implementation is very flexible. Some examples

```ruby
a, b, c = 1, 2, 3
# => [1,2,3]
# a = 1; b = 2; c = 3
a, (b, c) = [1, [2, [3, 4]]]
# => [1, [2, [3, 4]]]
# a = 1; b = 2; c = [3, 4]
```

For a more exhaustive description, check out http://po-ru.com/diary/destructuring-assignment-in-ruby/

At a minimum, it'd be nice if Mirah supported both
```ruby
a, b, c = 1, 2, 3
```

```ruby
a, b, c = [1, 2, 3]
```

#  Stuff in Ruby that is/isn't supported, or is different

## =begin / =end

Rib Rdb writes: "The new parser doesn't support this".  Use single
line comments instead

## The object model

The ruby object model is not the same as the java object model.  The
difference people seem to come up against most often is in static
methods.  Rib Rdb again: " Static and instance methods are all lumped
together, so you can't have an instance method with the exact same
name/arguments as a static method.  I believe the same thing goes for
fields"

You may also run into inheritance issues: see e.g.

http://groups.google.com/group/mirah/msg/5a8923432da594ed

## Extending an existing Java class 

is not currently supported, but is on the roadmap:

http://groups.google.com/group/mirah/msg/b3d5b34f9be0ecf8

**EDIT** This is supported now.

## optional args : not supported, use method polymorphism instead

mirah doesn't do optional method args in the ruby way.  However, you
can (like java) have have multiple methods with the same name and
different arguments

## HEREDOC is supported

http://groups.google.com/group/mirah/browse_thread/thread/b9cec92232187890

## the ruby standard library

The Ruby standard library is by and large not part of Mirah: try using
the equivalent Java functionality instead where available.  For example,

"You can use Collections.sort(list) {|a, b| ... } 

There's also Arrays.sort, but I don't think we support converting
arrays to Object[], so you'd have to use
Collections.sort(Arrays.asList(array)) {...} "

http://groups.google.com/group/mirah/msg/d6b0a971d61c17ae
