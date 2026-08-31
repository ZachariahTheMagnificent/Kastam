# Kastam

Kastam is an English-like declarative programming language designed for writing
technical specifications as actual code. Kastam is made to be as readable as
English as possible while also being more precise, removing a lot of the
clunkiness you often encounter when describing something technical in English.

Code is often written plainly then rewritten more optimally. You start by
straightforwardly mapping the program's inputs to its outputs. Then you optimise
it, removing intermediate results, folding multiple computations into a single
complex one, and using obscuse algorithms that are more memory efficient. The
rewritten version runs faster, but becomes less readable as a result.

Between the two versions, the how, as in how it is able to compute the output
from the input, is different. However, the what, as in what inputs are mapped to
what outputs, remain the same. They must remain the same in order for the later
version to be considered the optimal version of the same program. Otherwise, the
optimal version is simply wrong as it disobeys the original spec.

It'd be like writing a naive sorting algorithm then making an optimal version
that only partially sorts the list. It doesn't matter how fast it is if it
doesn't do its job properly.

Kastam is focused entirely on describing the what, giving you tools to write
plain "naive" code that's easy to understand while leaving the how to a
different language more suited for it like C++.

In that sense, it is similar to Python except it takes this premise to its
absolute extreme, forgoing the question of how entirely for the sake of writing
code that is as close to a plain-English technical specification as possible.

Kastam is intended to be used to automatically generate unit tests for various
languages, allowing you to ensure that the final optimal program is the same as
the one described in Kastam in terms of the mapping of inputs to outputs.

## Premise

Programming is essentially you telling the computer what to do. When figuring
out how to talk to the machine, it's often easier to start by talking to a human
instead.

Imagine that instead of having a machine execute your program, you have a very
diligent worker doing it. The worker would do all the computations, respond to
requests, get feedback, and draw out pictures on the whiteboard themselves.

How would you write a document that precisely tells this worker what you want
them to do, leaving no room for misinterpretation?

This is what highly-detailed technical specifications are in a nutshell.

Fun fact: this is what computers were originally; a dedicated role someone in
the office would take on. Modern computers used to be called electronic
computers to differentiate them from the original human computers that used to
fill our offices.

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
