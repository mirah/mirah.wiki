Mirah is very inspired by Ruby, but as it's built on the JVM, it shares many things with Java as well. Here are some of the differences between them

# No statements, only expressions*

Mirah borrows this from Ruby. In Ruby, like Lisp, everything has a value, even `if .. .. else .. end`. That's true in Mirah as well, though less so. In Java the only thing like it is the ternary operator `.. ? .. : ..`

#  Stuff in Java that is/isn't supported

## interfaces

are there.

http://groups.google.com/group/mirah/browse_thread/thread/6832ae248bf41bca#

## long integers

The L suffix for literal numbers is not supported but will be

http://groups.google.com/group/mirah/msg/3d03b1be06277b5e

## parameterized types (generics, type parameters) 

are not suported "but that really shouldn't matter; since the JVM erases 
generic types at runtime" - Charles Nutter

http://groups.google.com/group/mirah/msg/59b7a047fc854b93

## static fields

"Someone asked me today if Mirah supported static fields, and I had 
forgotten the answer. So I poked around and remembered that instance 
vars in static methods end up being static"

http://groups.google.com/group/mirah/browse_thread/thread/3a35eeed574e5310#

## Annotations

"Yes. We use $ instead of @.  For example 
$Deprecated 
def foobar; end 
The source code compiler doesn't support annotation values, but the 
bytecode backend should support string, class, and annotation values, 
as well as arrays of those types.  We use square brackets instead of 
parens around the values: "

http://groups.google.com/group/mirah/browse_thread/thread/37705643114f5d4a#

## Exceptions

"We use ruby's syntax for exceptions (except we don't support retry or 
catch/throw). "

"If you want to declare which exceptions a method throws you use the
throws macro [...] This is only required if you're using the .java
backend though as the .class backend doesn't check exceptions."

[ editorial interjection: praise be unto (Allah|the Lord|the FSM|Linus)!
Exception checking was always one of java's uglier misfeatures ]

## final and void

"in java final means the variable can't be modified after it's initialized, 
and you need to use it for all variables you access in a java closure. 
 Mirah has mutable closures so we don't have that restriction, and there's 
no way to mark something final. "

"If you're subclassing a java class or implementing an interface with a void 
method we should be able to infer that automatically.  The only time you 
need to specify void is if you want force a method to return void."

## packages

>I have tried 'package' keyword at top of the mirah script but that
>does not work.  Is it possible to compile mirah script into a package
>at this stage of development?

"Right now the package comes from the directory of the file. So if you
run mirahc foo/bar.mirah you get the class foo.Bar"

http://groups.google.com/group/mirah/browse_thread/thread/7d76cdf6b99f9ab2#