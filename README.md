# Kastam

Kastam is an English-like declarative programming language specifically designed
for writing highly-detailed technical specifications as code. Kastam is made to
be as readable as English as possible while also being more precise. As an
actual programming language with well-defined semantics, Kastam removes a lot of
the inaccuracy and clunkiness you often encounter when writing technical
specifications in English.

The reasons to use Kastam are the same reasons why you want to write a technical
specification:

1. You want to write an overview of what the program does.
2. You want to leave room for multiple possible implementations while also
   limiting the range of valid results they're expected to produce (e.g.
   allowing an implementation to use a less accurate computation for distance
   so long as the results remain within a +/-0.01m margin of error)
3. You don't want to think about the optimal implementation yet.
4. You want to give people flexibility in interpreting what certain actions mean
   (e.g. displaying a notification can mean different things on different
   platforms).
5. You want to give programmers complete freedom in optimising the code so long
   as the implementation returns the expected results. Example:
   - You're porting a game to different platforms.
   - You want to have an entirely specialised set of code for each platform.
   - Each set is specifically optimised for its assigned platform.
   - You still want the gameplay mechanics to be the exact same on a
     mathematical level across all platforms regardless of how they're
     optimised.

Kastam simply makes it easier to write such a spec while also allowing you to
automatically generate unit tests that ensure that the actual implemented
program matches the spec perfectly.

In other words, Kastam lets you write unit tests as a technical specification.

## Premise

### Optimisations are the enemy of Readability

Code is often written plainly then rewritten optimally. You start by computing
the desired final result in the most straightforward way. Then you optimise it,
removing intermediate results, folding multiple computations into a single
complex one, and using arcane algorithms that are more memory efficient.

Though the rewritten version runs faster, it is less readable than the original.
Compilers can do some of the rewriting for you but they can't do everything.

Between the two versions, the how, as in how the program computes the final
result, is different. However, the what, as in what is the desired final result,
remains the same. They *must* remain the same in order for them to be considered
versions of the same program. Otherwise, they're just outright different
programs doing different things.

It's like writing a program that produces squares then writing an "optimal"
version that produces hexagons instead. You're not optimising the program,
you're writing an entirely different one!

Whenever a compiler optimises a program and accidentally causes it to return
different results, the compiler developers are going to receive a lot of angry
emails from their customers. The ultimate rule to optimisation is this: **Never
change the final result!**

Kastam is focused entirely on describing the what: the final results the program
should produce. It allows you to write plain naive code that's easy to
understand and clearly outlines what the final result should be. It leaves the
how, the optimised list of steps needed to compute that result efficiently, to a
different language more suited for it like C/C++.

In that sense, it is similar to Python in that it is focused on writing easy to
understand code while implementing the performance critical code in C/C++. The
main difference is that Python is expected to be used as part of the final
implementation while Kastam merely describes the implementation's intended
results.

You *can* use Kastam code directly in the actual implementation but you're
primarily expected to use Kastam to write technical specifications and generate
unit tests that validate the results that implementations produce.

This allows the language's syntax to be greatly simplified so you can completely
focus on describing the design of the program. It gives you much more
flexibility in optimising the program than Python by mainly being used to
document the program's design and test the validity of the program's results and
isn't expected to be used in the final implementation.

### Why it's useful to start coding by writing a specification first

Programming is essentially you telling the computer what to do. When figuring
out how to talk to the machine, it's often easier to start by talking to a human
instead.

Imagine that instead of having a machine execute your program, you have a very
diligent worker doing it. The worker would do all the computations, respond to
requests, get feedback, and draw out the results on the whiteboard themselves.

How would you write a document that precisely tells this worker what results you
want them to draw out, leaving no room for misinterpretation, while leaving the
question of how they can get those results effectively for them to figure out?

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
steps to take to compute the results. They're more than smart enough to figure
that out on their own. This is why most of them move on to become programmers
to cover for the machine's inadequacies.

Starting with a general technical specification lets you not worry about the
specific API call syntax. You can focus entirely on the intended objectives of
the program. You don't even need to think about how to achieve those objectives
optimally yet as that's something for the programmers to figure out later.

Technically, you can do this directly in multiple other programming languages by
writing interfaces that enforce a contract. However, most languages feel lacking
in this area and there's a lot of cruft that you have to deal with.

Writing in plain-English is troublesome too as English isn't as precise as
actual code in terms of describing computer programs.

We are hoping to fix this by designing Kastam to be the language made solely for
writing specifications.
