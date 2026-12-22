---
title: "I Didn't Know What Was Filling My Mac, So I Built Void"
date: 2026-12-21
categories: [project, macos]
---

Somewhere on a lot of Macs there is a folder called `UBF8T346G9.Office`. It can be large. It looks like a cat walked across a keyboard.

Do you delete it? Is it important? Is it *evil*? (It belongs to Microsoft Office, so, you decide.)

That's my whole problem with a full disk. Plenty of tools will show you how big things are and hand you a delete button. What I wanted first was someone to tell me what the thing *is*. So I built [Void](https://void.tgoyal.me), a small free Mac app that does that.

## Reading other people's complaints first

Before building much, I went through the complaints people had filed against other disk cleaners and space viewers. A pattern showed up fast.

The scary one was "your app removed something and broke my stuff". After that: sizes that were wrong, scans that sat at 100% forever, and a giant mystery blob that no tool would explain.

So the first version had no delete button at all. It could look, explain and nothing else. It's hard to destroy someone's photo library when you're physically unable to.

## Saying "I don't know" is a feature

Every folder gets one short answer: safe to clear, re-downloads, check first, leave it, or not sure.

*Not sure* is my favourite one. The easy way to make an app look smart is to guess, and a confident wrong guess about your files is the worst thing a tool like this can do. If Void doesn't recognise something, it says so.

## Sizes lie

A virtual disk can claim to be 460 GB while using 8. Some files that appear to be on your Mac are really sitting in the cloud. Some are one file wearing two names.

Void counts the space that's actually used, skips cloud-only files so scanning never downloads anything, and shows the parts it couldn't measure instead of quietly leaving them out. It uses no network, so what's on your disk stays your business.

## Then it earned a delete button

Looking without touching gets old quickly. You find 20 GB of junk and then have to go hunt it down in Finder yourself.

So now there's Move to Trash, with manners. It asks first, tells you if something has the file open, and only ever moves things to the Trash, so you can change your mind. It flatly refuses to move macOS, your keys and passwords, your main folders or anything synced to iCloud.

It also browses like Finder: click to see what something is, double-click to go inside. The look is black and Matrix green, because if I'm going to stare into the void it should at least look like one.

## Try it, with one honest warning

[Download it here](https://github.com/tejalgoyal2/void/releases/latest) or read [the code](https://github.com/tejalgoyal2/void). It's written in Rust and it's open source.

The warning: I don't pay for an Apple developer account, so macOS will block it the first time. You have to go to System Settings, Privacy & Security, and choose Open Anyway. If you've read my [OnTop post](/posts/2026/04/07/building-ontop/), you know Apple and I have this conversation often.

The Intel build also hasn't met a real Intel Mac yet. And if it shrugs at a folder you recognise, teaching it is a one-line change.

---

*Built on a very full Mac, December 2026. Tell me the strangest folder you find on [LinkedIn](https://linkedin.com/in/tejalgoyal).*
