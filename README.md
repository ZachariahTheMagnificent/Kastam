# Kastam

Kastam is an English-like declarative programming language specifically designed
for writing highly-detailed technical specifications as actual code. Kastam is
made to be as readable as English as possible while also being more precise. As
an actual programming language with well-defined semantics, Kastam removes a lot
of the inaccuracy and clunkiness you often encounter when writing technical
specifications in English.

The reasons to use Kastam are the same reasons why you want to write a technical
specification:

1. You want to describe what a program does.
2. You don't want to think about optimisations yet.
3. You want to give programmers a lot of flexibility when implementing certain
   details while strictly enforcing every other detail. Example:
   - You're porting a game to different platforms.
   - You want to have an entirely different set of code for each platform.
   - Each set is specifically optimised for its assigned platform.
   - You still want the gameplay mechanics to mathematically be the exact same
     across all platforms regardless of how they're optimised.

Kastam simply makes it easier to write such a spec.

## Premise

### Optimisations are the enemy of Readability

Code is often written plainly then rewritten optimally. You start by plainly
mapping the program's inputs to its outputs. Then you optimise it, removing
intermediate results, folding multiple computations into a single complex one,
and using arcane algorithms that are more memory efficient. Though the rewritten
version runs faster, it is less readable than the original.

Compilers can do some of those optimisations for you but they can't do
everything.

Between the two versions, the how, as in how it computes the output from the
input, is different. However, the what, as in what inputs are mapped to what
outputs, remain the same. They *must* remain the same in order for them to be
considered as different versions of the same program. Otherwise, they're just
outright different programs trying to do different things.

It's like writing a program that outputs squares then writing an "optimal"
version that outputs rectangles instead. You're not optimising the program,
you're just writing an entirely different program instead!

Whenever a compiler optimises a program and breaks its input-to-output mapping, 
the compiler developers are going to receive a lot of angry emails from their
customers.

Kastam is focused entirely on describing the what, the plain mapping of inputs
to outputs. It allows you to write plain "naive" code that's easy to understand
while leaving the how, the optimised list of steps needed to compute that
mapping efficiently, to a different language more suited for it like C++.

In that sense, it is similar to Python in that mathematicians love Python since,
unlike other languages, it lets you skip writing certain computation steps that
are irrelevant when specifying pure mathematical logic. Kastam takes this
premise to its absolute extreme, forgoing the ability to write these irrelevant
computation steps entirely, simplifying the language's syntax so you can
completely focus on describing pure logic of the program.

### Why you should always start by writing a specification

Programming is essentially you telling the computer what to do. When figuring
out how to talk to the machine, it's often easier to start by talking to a human
instead.

Imagine that instead of having a machine execute your program, you have a very
diligent worker doing it. The worker would do all the computations, respond to
requests, get feedback, and draw out pictures on the whiteboard themselves.

How would you write a document that precisely tells this worker what you want
them to do, leaving no room for misinterpretation?

This is what highly-detailed technical specifications are in a nutshell.

Fun fact: this is what computers were originally; a dedicated role people in the
office would take on. Modern computers used to be called electronic computers to
differentiate them from the original human computers that used to fill our
offices.

![Female computer looking through a microscope, writing down her observations, and doing some computations manually with the help of an old-fashioned calculator](https://upload.wikimedia.org/wikipedia/commons/f/f5/X-4_with_Female_Computer_%289467782468%29.jpg)

Rather than running your Python code on a machine, you'd instead give that code
to an actual person that'll "manually" execute the program themselves, so this
premise isn't as farfetched as you may think.

Starting with a general technical specification lets you not worry about the
specific API call syntax. You can focus entirely on the intended logic of the
program. You don't even need to think about structuring the program optimally
as you're just focusing on the input to output mapping that will (and must)
remain the same after optimisations are done anyway.

Technically, you can do this in multiple preexisting programming languages by
writing interfaces that enforce a contract. However, most languages feel lacking
in this area and there's a lot of cruft that you have to deal with.

Writing in plain-English is troublesome too as English isn't as precise as
actual code in terms of describing computer programs.

We are hoping to fix this by designing Kastam to be the language made solely for
writing specifications.
