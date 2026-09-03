# Kastam

Kastam is an English-like declarative programming language specifically designed
for writing highly-detailed technical specifications as code. Kastam is made to
be as readable as English as possible while also being more precise. As an
actual programming language with well-defined semantics, Kastam reduces a lot of
the clunkiness and misunderstandings you can have when writing technical
specifications in English.

The reasons to use Kastam are the same reasons why you want to write a
highly-detailed technical specification:

1. You want to write an overview of what the program does.
2. Mathematically defining what results the program should produce can help you
   figure out how you can implement it (e.g. when figuring out how to implement
   a chess program that computes how to get checkmate, you can start by first
   defining what "checkmate" means mathematically).
3. Having a clear definition of what results the program is intended to produce
   can help inform you on how you can implement it optimally.
4. You want to leave room for multiple possible implementations while also
   limiting the range of valid results they're allowed to produce (e.g. allowing
   an implementation to use a less accurate computation for distance so long as
   the results remain within a +/-0.01m margin of error)
5. You want to give people flexibility in interpreting what certain actions mean
   (e.g. displaying a notification can mean different things on different
   platforms).
6. You want to enforce constraints on what results compliant implementations can
   produce but otherwise give them complete freedom in optimising the code.
   Example:
   - You're porting a game to different platforms.
   - You want to have an entirely specialised set of code for each platform.
   - Each set is specifically optimised for its assigned platform.
   - You still want the gameplay mechanics to be the exact same regardless of
     what platform it is on.

Kastam simply makes it easier to write such a spec while also allowing you to
automatically generate unit tests that ensure that implementations match the
spec perfectly.

In other words, Kastam lets you write unit tests as a technical specification
that is just as readable as plain-English.

## Premise

### What a program is vs How a program works

When defining a program, there are two questions: what and how. The what defines
what is the intended result of the program. The how is how the program can
produce that result.

It can be confusing when what and how have the same answer. For example, a
dollar amount's cent value is defined as the dollar amount multiplied by 100.
How a program can produce that result is... by multiplying the dollar amount by
100...

What you eventually find is that this case is merely the exception and in the
larger world of programs, the question of what is a whole lot easier to answer
than the question of how.

What is a sorted list? It is a list where for each element, if there is another
element after it, it has to be smaller or equal to that element. For full
clarity, empty lists and lists with only one element are considered sorted.

How do you shuffle a list's elements around to get a sorted list? It's
complicated. There's multiple ways to do it and they all have their tradeoffs.

You're going to encounter a lot of situations where it's far easier to answer
the question of what than it is to figure out the answer to how. Oftentimes,
when figuring out how, you should start by clearly outlining what results you
intend to produce.

This is what technical specifications are for. With Kastam, you can write
technical specifications that are clearer than the plain-English version while
remaining just as readable.

### Optimisations are the enemy of Readability

Code is often written plainly then rewritten optimally. You start by computing
the intended results in the most straightforward way. Then you optimise it,
removing intermediate steps, folding multiple computations into a single complex
one, and using arcane algorithms that are more memory efficient.

Though the rewritten version runs faster, it is less readable than the original.
Compilers can do some of the rewriting for you but they can't do everything.

Between the two versions, the how, as in how the results are computed, is
different. However, the what, as in what are the intended results, remains the
same. They *must* remain the same in order for them to be considered versions of
the same program. Otherwise, they're just outright different programs doing
different things.

It's like writing a program that produces squares then writing an "optimal"
version that produces hexagons instead. You're not optimising the program,
you're writing an entirely different one!

Whenever a compiler optimises a program and accidentally causes it to produce
different results, the compiler developers are going to receive a lot of angry
emails from their customers. The ultimate rule to optimisation is this: **Never
change the program's results!**

Kastam is focused entirely on describing the what: the intended results the
program should produce. It allows you to write plain naive code that's easy to
understand and clearly outlines what the intended results should be. It leaves
the how, the optimised list of steps needed to compute that result efficiently,
to a different language more suited for it like C/C++.

In that sense, it is similar to Python in that it is focused on writing easy to
understand code while implementing the performance critical code in C/C++. The
main difference is that Python is expected to be used as part of the final
implementation while Kastam merely describes the implementation's intended
results.

You *can* use Kastam code directly in the actual implementation but you're
primarily expected to use Kastam to write technical specifications and generate
unit tests that validate if implementations produce the intended results.

This allows the language's syntax to be greatly simplified so you can completely
focus on describing the intention of the program. It gives you much more
flexibility in optimising the program than Python by removing itself from the
final implementation, only being used to document and validate the code, then
getting out of the way in the final build.

### Why it's useful to start coding by writing a specification first

Programming is essentially you telling the computer what to do. When figuring
out how to talk to the machine, it's often easier to start by talking to a human
instead.

Imagine that instead of having a machine execute your program, you have a very
diligent worker doing it. The worker would do all the computations, respond to
requests, gather feedback, then present the results to you on the whiteboard.

How would you write a document that precisely tells this worker what results you
want them to achieve, leaving no room for misinterpretation, while leaving the
question of how they can achieve those results effectively for them to figure
out?

This is what highly-detailed technical specifications are in a nutshell.

Fun fact: this is what computers were originally; a dedicated role people in the
office would take on. Modern computers used to be called electronic computers to
differentiate them from the original human computers that used to fill our
offices.

![Female computer looking through a microscope, writing down her observations, and doing some computations manually with the help of an old-fashioned calculator](https://upload.wikimedia.org/wikipedia/commons/f/f5/X-4_with_Female_Computer_%289467782468%29.jpg)

Rather than running your Python code on a machine, you'd instead give that code
to an actual person that'll "manually" execute the program themselves, so this
premise isn't as farfetched as you may think.

Compared to machines however, you don't have to tell them the precise optimal
steps to take to achieve the intended results. They're more than smart enough to
figure that out on their own. So rather than giving them Python code, it'd be
more accurate to say you'll give them technical specifications and they'll
figure out the rest.

This is why most of them move on to become programmers; their job basically
didn't change. They're still reading technical specifications and turning them
into an optimal list of steps to take to achieve the intended results. The main
difference is that those steps get written down rather than remain in their
heads and they're having the machines execute those steps for them rather than
doing it manually.

![A group of female computers taking a group photo outdoors](https://upload.wikimedia.org/wikipedia/commons/e/e2/207469main_computers-p-163-500.jpg)

Starting with a general technical specification lets you not worry about the
specific API call syntax. You can focus entirely on the intended objectives of
the program. You don't even need to think about how to achieve those objectives
optimally yet as that's something for the programmers to figure out later.

Technically, you can write technical specifications directly in multiple other
programming languages by writing interfaces that enforce a contract. However,
most languages feel lacking in this area and there's a lot of cruft that you
have to deal with.

Writing in plain-English is troublesome too as English isn't as precise as
actual code in terms of describing computer programs.

Kastam is designed to fix this issue by being a language made solely for writing
technical specifications you can generate unit tests from.

## Design of the language

### Break complex concepts down and give each component a name

Kastam is a declarative programming language. That means that it is focused on
giving everything a name. Many languages let you name things but declarative
programming languages let you name *absolutely everything*.

Imagine giving an if statement a name. You can then refer to it with that name
and reuse it in different parts of your code. Now imagine giving the if
statement *within* that if statement a name. You can then swap that if statement
with other if statements to create new if statements. That's the level of naming
things that declarative languages give you.

This ability is so useful that most programming languages have become more
declarative over time like JavaScript with the addition of lambdas. Because
these languages weren't designed to be declarative from the start, their syntax
can be more limited compared to an actual declarative language.

In Kastam, it's all about naming things or rather "declaring" objects. Kastam
code is filled with statements where each statement "declares" an object with a
name and describes what they are mathematically. Kastam statements do not
execute actions inherently. They do not print to the console nor read from the
network. They only exist to declare objects with names and give a mathematical
description of them.

A generator can read those descriptions and generate unit tests that execute the
actions needed to test the conformance of your implementations. Generators can
also generate code that implementations can use if you just want a naive
implementation of the objects Kastam describes and you don't need to optimise
that implementation any further.

Being a language that can do nothing more but make declarations and describing
objects mathematically streamlines the code into just being a bunch of math
equations with different names describing specific objects. You do not need to
specify how the code manages memory, you do not need to specify the control
flow, and you most certainly do not need to figure out how to do I/O properly.

You may use Kastam to describe things like how control flow or memory management
should work in compliant implementations but the *descriptions themselves*
aren't expected to do these things.

This solves the issue of doing things like writing unit tests for C/C++ programs
in C/C++. You can write unit tests in C/C++ to test if your C/C++ program has
memory leaks in them but if the unit tests *themselves* have memory leaks,
you're in for a bad time. You'll have an easier time writing the unit tests in
Python which a lot of C/C++ projects do. Even then, Python still expects you to
manage some of the control flow and I/O increasing the possibility for your unit
tests to be buggy themselves.

Kastam lets you not worry about that. Just describe your objects mathematically
and the Kastam generators will do the rest. You may even find that the code is
more readable too to the point that you don't need a plain-English technical
specification and can just write the technical spec in Kastam directly.
