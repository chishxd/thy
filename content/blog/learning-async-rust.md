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
[^blocking tasks] 



[^blocking tasks]: The tasks that need waiting, like when downloading a file from network, or exporting a video, etc
