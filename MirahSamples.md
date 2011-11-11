Most Mirah code looks roughly like Ruby code with occasional type annotations. Here are a few quick examples.

## A simple class

Classes look basically like they do in Ruby, using `<` for extension.

```ruby
class Foo
end

class Bar < Foo
end
```

Interfaces are implemented by using the `implements` keyword, as in Java, but within the body of the method.
This visually separates interfaces from type definition, and avoids long chains of interfaces when multiple
are implemented.

```ruby
class Baz
  implements Runnable

  def run:void
  end
end
```

## Printing text to stdout

Mirah uses the `puts` keyword as a shortcut for `System.out.println`. Of course the latter works just the
same.

```ruby
def add_one(a:int)
  puts a + 1
end
```

## Defining methods

Methods are defined using the same syntax as Ruby, but in most cases arguments must be explicitly typed.
Type declarations take the form seen in Scala, with the variable name followed by a colon and the type.

```ruby
def printN(str:String, n:int)
  n.times do
    puts str
  end
end
```

A simple `def` will define the method as static when at toplevel (as though it were a "class method" of the
current script) or as an instance method when used inside a class. To define a static method inside a class,
use the `def self.x` form as in Ruby.

```ruby
class StaticUtils
  def self.add(a:int, b:int)
    a + b
  end
end

puts StaticUtils.add(3, 4) # prints "7"
```

## Comments

Mirah supports the "here to end of line" comment form from Ruby, using the hash symbol `#`.

```ruby
# This is the most amazing class ever
class AmazingClass
  def initialize
    @amazing = true # set amazing to 'true'
  end
end
```

## Fibonacci

The code for fib is largely unchanged from the Ruby version, with the only obvious difference being the type declaration. Here, a Ruby symbol :fixnum is used. In the JVM backend for Mirah, this ends up compiling to a primitive 32-bit int

```ruby
def fib(a:fixnum):fixnum
  if a < 2
    a
  else
    fib(a - 1) + fib(a - 2)
  end
end
```

Note that the return value of this method, as all methods in Mirah, is inferred from the exit points. The type inference engine will raise an error if multiple exit points have incompatible types.

Note also that fixnum is a synonym for "int" in this case.  You can use either or.

## More

More samples may be found at Howto and on [github] [1]

See also [[MirahHowto]]

  [1]: https://github.com/mirah/mirah/tree/master/examples