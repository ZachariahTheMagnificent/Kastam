# Kastam

Kastam is a declarative programming language designed for writing technical
specifications in an English-like way. Kastam is designed to be as readable as
English as possible while also removing a lot of the clunkiness you often
encounter when describing something technical in English.

Kastam is intended to be used to automatically generate unit tests for various
languages, allowing you to enforce the correctness of your programs and ensure
that they run according to spec at least on a fundamental level before having to
manually test it yourself.

In other words, it stops your coworkers from bothering you as much by turning
the technical spec into actual test code that can validate your coworkers' work
on your behalf while still remaining as readable as plain English.

## Premise

Programming is essentially trying to tell the computer what to do. When figuring
out how to talk to the machine, you could start by talking to a human instead.

Imagine that instead of having a machine execute the program, you have a very
diligent worker doing it. The worker would do all the computations, send out
documents (talk to the internet), get feedback (take in input), and draw out the
report themselves (display to the computer monitor).

How would you write a document that precisely tells this worker what you want
them to do, leaving no room for misinterpretation?

This is what technical specifications are in a nutshell.

Fun fact: this is what computers were orignally; a dedicated role someone in the
office would take on. Modern computers used to be called electronic computers to
differentiate them from the original human computers.

![Female computer looking through a microscope, writing down her observations, and doing some computations manually with the help of an old-fashioned calculator](https://upload.wikimedia.org/wikipedia/commons/f/f5/X-4_with_Female_Computer_%289467782468%29.jpg)

Rather than running your Python code on a machine, you'd instead give that code
to an actual person that'll "manually" execute the program themselves, so this
premise isn't as farfetched as you may think.

Starting with a general technical specification lets you not worry about the
platform-specific API calls. You can read and write the "code" in a language
most people use regularly: English. The fact that writing things that way often
results in "unoptimal" code is irrelevant since it's not the actual code that'll
get executed but rather the description of it.

The correctness of a program isn't determined by how optimal its code is. It's
simply about ensuring that the program sends out the right output (e.g. to the
screen/internet) for all the possible inputs (e.g. from your keyboard/internet).

A technical specification can specify the unoptimised, naive implementation of
the program and you can check if the optimised version matches it in terms of
input/output.

If you write your technical specification in Kastam, you can generate tests that
do this for you automatically.
