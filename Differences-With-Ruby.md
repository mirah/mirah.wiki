Mirah is inspired by Ruby, but it is a different language. It has a different parser. While we've worked to support most of Ruby's handy syntactical structures, the parser doesn't support quite a few. Also, as a static language, Mirah's metaprogramming gymnastic abilities are not as flexible as Ruby, and look a bit different.

#Object Model

The trickiest thing about coming to Mirah from Ruby is that Mirah uses the JVM's object model, which has all sorts of interesting implications. One of them is that classes are *not* objects. Mirah pretends that they are objects for some syntax constructions, but if you start getting into using inheritance and class methods, they may not work as you expect.

#Syntax

##case expressions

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


##destructured assignment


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