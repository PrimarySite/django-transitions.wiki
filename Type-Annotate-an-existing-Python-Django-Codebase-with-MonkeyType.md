
# Why Add Types?

There has been quite a buzz around type annotations in the recent past, so you may ask yourself if type checking is something you should do.
This article is not a general introduction to type annotations and type checks, I recommend [Hypermodern Python: Typing](https://cjolowicz.github.io/posts/hypermodern-python-04-typing/) to get an overview of the background. 

In a Nutshell citing the above article: 
"Type annotations are a way to annotate functions and variables with types. Combined with tooling that understands them, they can make your programs easier to understand, debug, and maintain. A static type checker can use type annotations and type inference to verify the type correctness of your program without executing it, helping you discover many bugs that would otherwise go unnoticed."
or Dropbox puts it like this: "If you aren’t using type checking in your large-scale Python project, now is a good time to get started — nobody who has made the jump I’ve talked to has regretted it. It really makes Python a much better language for large projects." 

# Do Not Let Legacy Code Become Technical Debt

As Dropbox describes in 
[Our journey to type checking 4 million lines of Python](https://dropbox.tech/application/our-journey-to-type-checking-4-million-lines-of-python) it is quite daunting to type annotate an existing codebase. The article describes in depth how you can approach gradual improvements with type annotations to your codebase.

# Enter MonkeyType

# Setup For a Django Project with Pytest

# Little Helpers