+++
title = "Learning Async Rust"
date = 2026-12-18
draft = true
description = "Reading from the rust book and putting it here as I understand it"
+++

So, I am still learning rust to a big extent.. There's ALOT to understand about in this language.
And I am currently reading about async programming in rust!

<!--more-->

[The Rust Book](https://doc.rust-lang.org/book/) has been very helpful in many places, and occasional
practice on [rustlings](https://rustlings.rust-lang.org/) helps understanding concepts much better.

I did not feel like I need to *write* anything before today, but async is kinda complicated, so I guess I
will just keep stuff here as a draft to what I understand.

---

# So, What is Async?

Asynchronous programming, often just shorthanded to async, is a concept of multitasking, which is VERY commonly used by
Operating System under the hood to allow us for multitasking easily.
But the issue with only letting OS handle the async is that it will pause the entire program when there is only a single
[^blocking tasks], for example in a download manager app, the app should not stay blocked after starting one download, the UI
and other operations should still be working.
So this is when async programming comes into play. The async runtimes in rust(like tokio) will decide how tasks should run while
keeping the actual program non-blocking, so that OS does not freeze everything for a single task.
Different runtimes use different approach towards how to implement async, but the people who use this abstracted runtime only
have to care about API changes and not the implementation.

When we use async, we tell the runtime which parts of this programs can be interrupted and continued.. Giving us granular control of
the program with effective behaviour.

To make this possible, Rust has a few building blocks, named *futures*, `async` and `await`.
`async` and `await` are just basic keywords just like `let` and `fn`, while A future is a value that may not be ready
now but will become ready at some point in the future. Rust has `Future` trait.. which allows any type of data which implements
this data to be indicated as a future

> [!NOTE]
>Sorry if somethings don't make sense to you, traits and stuff should be read from the book, but for those who have
>written code before but just not rust, traits are like interfaces from Java or Golang



[^blocking tasks]: The tasks that need waiting, like when downloading a file from network, or exporting a video, etc
