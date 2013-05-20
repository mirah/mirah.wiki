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

## Literals

Mirah supports most of Ruby's literals. Strings are enclosed in `"` or `'` characters, with only the `"`
form supporting interpolation. Literal integer and double values are as in Ruby. Regular expression literals
are as in Ruby, enclosed in `/` characters.

```ruby
str = 'non-interpolated string'
str2 = "interpolated is better than #{str}"
answer = 42
pi = 3.14159265358979323846264
regex = /\d(cow)+\w\\/ # in Java, this would be "\\\\d(cow)+\\\\w\\\\\\\\"
```

## Closures

Closures take the same form as Ruby blocks, supporting both `do ... end` and `{ ... }` forms and applying
the same precedence rules as in Ruby (with `do ... end` applying to the outermost in a chain of calls and
`{ ... }` applying to the innermost). Parameters are specified as in Ruby, and generally infer their type
from use.

```ruby
str = '1 2 3 4 5'
str.split.each do |x| # x is a String
  puts x + 10
end
```

Closures are generally defined in two ways: as macro expansions or as anonymous implementations of an
interface. The `each` example above is a macro available on all array and java.util.Collection types, and
expands inline to a simple loop. The next example, creating a new java.lang.Thread, uses the closure body
as an anonymous implementation of java.lang.Runnable.

```ruby
thread = Thread.new do
  # this is the public void run() body
  10.times {|i| puts "Hooray for iteration #{i}"}
end
thread.start
```

Note that since this is a java.lang.Thread, a call to Thread#start is required, where in Ruby the thread is
started on creation. 

## Optional semicolons and parentheses

Semicolons are only required when separating lines of code that occur on the same line of a script. Parentheses are required only when necessary to disambiguate long strings of code.

```ruby
a = 'hello goodbye'
split = str.split ' '
split.each do |str|
  str += 'foo'; puts str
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

## Importing Classes

Import syntax is as in Java, except that the trailing semicolon is again optional.

```ruby
import java.util.ArrayList
import javax.swing.JFrame
```

As in Java, the `java.lang` package is implicitly imported.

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

More samples may also be found on the [tutorials](Tutorials) page and in the [examples][1] directory.

  [1]: https://github.com/mirah/mirah/tree/master/examples