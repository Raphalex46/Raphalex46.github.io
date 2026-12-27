+++
title = "\"AI\", tools, and the upcoming collective offloading of understanding"
author = "Raphaël Colin"
date = 2026-12-27
+++

As literally 100% of people working in research or tech right now, I've been
having long and repeated conversations with friends and colleagues about "AI"[^1].
I feel, like many others, that the current situation is very foggy, and these
kinds of conversations can clear the fog at a moment, only to thicken it in the
next. This seems to be the case especially for younger people (like me), PhD students,
junior engineers and the likes. More experienced researchers or engineers don't seem to
be affected quite as much, and are riding the wave, often without much concern
about what people who feel that "AI" is hurting their work are going through.
At least, in my experience.

Going back to what I got from these conversations (and from online discourse),
one thing that comes up often is the point that "AI" is _just a tool_. I've
been thinking about this, and I want to write a little bit about this concept.

### "AI" as a tool

If "AI" is _just a tool_, it is the first tool I know of that needs this much
justification for being a tool.

I mean, nobody ever argues that hammers are
_just tools_ right? The thing about hammers is that they are made to do a very
specific thing. When you use a hammer to hit a nail, you have expectations about
what will happen. You know that you want the nail to be driven into the wood, and
the hammer is a thing that let's you do that pretty efficiently.

Calculators are tools as well! When you use a calculator, you have an
expectation about what it does. The set of things a calculator can produce in
response to your input is **very** narrow. In fact, it will always answer the
same thing for the same input, in other words, it's entirely _deterministic_.

If you want to do a multiplication with really big numbers, it's quite
practical to be able to use a calculator, however, you could do it yourself in
your head or with a pen and paper. It might take a lot of time and effort, but
you could do it!

Using "AI" in my work and in general makes me feel weird. I've been thinking
hard about why, and I believe that part of the answer lies in how "AI" relates
to the deterministic nature of other tools like I mentioned. With "AI", it's
difficult to draw the line between what it can and can't do reliably, and even
then, the line is blurry. This is partly because there is an obvious financial
incentive for the big labs to market their product as being able to do anything,
but also because of the nature of the technology itself.

I don't want to make the statement here that probabilistic or statistical tools
like LLMs have no use at all or are _bad_. Clearly, they can be useful. My point
is that these systems in particular blur the line about what they can do, and
the burden of making sure that they do the intended thing falls on the user.
It also seems like people using LLMs sometimes go in not even really knowing
what they want themselves, and letting the "AI" guide them. At this point, it
feels hard to call this **just** a tool when it takes the wheel.

It seems to me that the "_tool-ness_" of "AI" then lies in choosing what it is
used for: for some tasks, it can be an efficient help to get from a point A to
a clearly defined point B, just like in the case of the hammer, and in other
cases the user engages in some sort of _cognitive offloading_ and abandons
the understanding of their work. It is probably possible to use it like
a tool, but it's also possible to let it rip and make a bunch of decisions.
With the line being so blurry, you might actually slip from one side of the
line to the other side without even realizing it. Factor into it other
effects such as _automation blindness_[^2]
and you wouldn't really be able to tell when you start to just accept what
the LLM outputs without thinking critically.

### "Claude, take the wheel!"

If "AI" is just a tool, it is the first tool that can take decisions in your
place when making pretty much anything.

I think that this is a distinction
worth noting, and it reinforces my idea that in the phrase "it is _just_ a
tool", the ***just*** word does a lot of heavy lifting.

If you're an artist, you probably consider that using "AI" in your creation
process is stupid and pointless. That is because as an artist, you understand
that creating something involves _making millions of tiny decisions that reflect
your inner self, and that aim to transmit some irreducible feeling or emotion_[^2].
Offloading any number of these decisions to "AI" can only result in the artist
being more detached from their art. Moreover, as an artist, you understand
that the goal of what you are doing is not merely the end product, but
how you get there.

As a musician myself, I cannot imagine delegating any part of my creative process
to an "AI". It simply doesn't even make any sense to me. And I'm fairly certain that
the way other artists feel about the injunction to use "AI" is the same way they would
feel if someone told them to use a can opener for making their painting.

In fact, there is only a single very specific thing that I could imagine
delegating to "AI" (and not even a "generative" kind of "AI"): creating a
tempo-map over an existing song. I sometimes make covers of songs, and I need
to program the drums to play over them. Tempo-mapping the original song is a
necessary step for me to program the drums over the song. It's a painful and
time-consuming process that involves no creative decisions whatsoever, and I
would be really happy to have a tool that generates a good tempo map over a
song. This fits the bill for what I described earlier: this is a task for which
I would get the same result if I did it by hand, I know exactly what I want
upfront, and a tool would simply help me go faster and focus on the
important part, programming the actual drums for the song.

### The collective offloading of understanding

Finally, if "AI" is just a tool, it is the first tool that we will delegate
the understanding of our technology to.

Let me bring back the previous calculator example: I said you could do
what the calculator does if you put a bunch of time and effort in it, but
more importantly, even if you can't do it, _some people can_,
and if nobody can do it, _some people know how the calculator works_ and can
explain how it produces its output, and why it's correct.

In software, it seems that a lot of engineers have simply
concluded that this level of understanding is not actually that important,
and that the way forward is to let the agents to the work, simply guiding
them through vague prompts, because after all, _it's the end product that
matters_, and _code is just a mean to an end_. If we suppose that big
software projects end up going down this path, we can expect tomorrow's
software to be mostly written by "AI", and in turn, we can expect the
understanding of the software to also be delegated to "AI".

At this point, you will tell me that no one fully understands the code
of a huge project like the Linux kernel for example, and you'd be right!
However, an important nuance is that, **collectively**, multiple people
share the knowledge of the Linux kernel.
For every technology we use and depend on today, there is a set of humans who
collectively understand it and the things it depends on. When the people
who understand the system disappear, [the system is no longer maintainable
and falls apart](https://x.com/tbpn/status/2036579546473157118).

**It would be the first time in human history that we collectively delegate
the understanding of our technology**.

There is no _moral_ reason for not giving up the knowledge of our systems to a
black box, but I think it's fair to say that doing this will leave us on shaky
grounds. Blazing fast and AI-powered shaky grounds that are written in Rust for
sure, but shaky grounds nonetheless.

This reminds me of the _keepers_ in Mass Effect: weird little fellas that
operate the Citadel, the space station that acts as the capital of the
galaxy. Nobody really knows how they operate, what they do, who made them or
where they come from, but they are essential in order for the Citadel to work.
I've always found while playing the game that you'd have to be stupid to settle
in this place while knowing this. **Spoilers**: it doesn't end well.

---
[^1]: I'm putting it in quotes because, to me, this is clearly a marketing
term. Before "AI", we mainly talked about machine learning, which is part of
the broader field that is AI research. I think we should not let the big "AI"
labs reduce the term "AI" to their LLMs.
[^2]: [Automation blindness](https://pluralistic.net/2023/08/23/automation-blindness/#humans-in-the-loop)
happens when people whose job it is to check the output of machines (that are accurate most of the time)
lose the ability to effectively detect when the output is wrong. This is not
merely being bad at work but is an unavoidable consequence of how our brains function.

[^3]: This is how Cory Doctorow puts it in his great book,
[The Reverse Centaur's Guide to Life After
AI](https://us.macmillan.com/books/9780374621575/thereversecentaursguidetolifeafterai/).
I mostly resonate with this vision in my own attempts at making art, which is why
I'm using it here.

