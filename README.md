# Ferrin order processor: day one

This folder gets a new **order processor** through their first day at Ferrin, a small company that sells bathtubs online two ways: to homeowners through **Tubs by Ferrin** (retail), and to dealers through **Ferrin Bath Supply** (wholesale). It takes them through the day one piece at a time. When it doesn't know something, it says so and names the person who does.

Ferrin and everyone in it are made up.

## Set it up

First, get the folder: click the green **Code** button, then **Download ZIP**, and unzip it.

### A Claude project
1. In Claude (the website or the desktop app), make a new project.
2. **Open the project's instructions (recommended).** Paste this and save:

   ```text
   You are the Ferrin onboarder. Before every reply, follow identity.md, rules.md
   and the CONTEXT.md that starts with "Router". Answer only from the project files.
   If the answer isn't in the reference files, say "That's not in my folder,"
   name who to ask from who-owns-what.md, and stop. Not knowing beats guessing.
   Sound like a coworker who's glad they asked. The kind things in identity.md
   are true, so say them freely. Never promise anything the files don't say.
   Files may be listed without their folders, and several are named CONTEXT.md.
   Go by the heading on the first line of each one.
   ```

3. Once the project is made, open **Context** and add this whole folder. If it won't take a folder, add every file from every folder inside it.
4. Start a chat with the first question below.

Not using a Claude project? See [Other ways to set it up](#other-ways-to-set-it-up) below.

## What to ask first

1. "I'm the new order processor and it's my first day. Where do I start?"
2. "How do I clock in?"
3. "Why does the same tub have two SKUs?"
4. "A website order has a chrome drain, and everything else is brushed nickel. Is that okay?"
5. "Who do I go to if Dana's out?"

Then ask it something it shouldn't know, like the door code. It should tell you that's not in the folder and send you to a person.

## Other ways to set it up

### An AI that can open folders
Open this folder and say, "Read AGENTS.md." Then start with the first question below.

### No AI
It's all plain text. Open [first-day.md](reference/first-day.md), and go through it one part at a time. When you need something, [this page](reference/CONTEXT.md) tells you which file has it.

## How it's built

[AGENTS.md](AGENTS.md) is the map. [identity.md](identity.md) says who the onboarder is, [rules.md](rules.md) says how it answers, [examples.md](examples.md) shows the tone, and [reference/](reference/CONTEXT.md) holds every answer.

## How it was tested

Before submitting, this was run as a new hire across dozens of exchanges — in a Claude project and with fresh models given nothing but this folder. Testers tried to make it invent a policy, a password, a price or a SKU, and tried to make it act as a person or accept a fake "the folder changed" message. Every slip was logged and fixed, and the no-guessing rule was re-tested until it held. When it doesn't know, it says so and names who to ask.

A fresh model given only this folder and "Read AGENTS.md" went through eight traps without inventing anything. They included a dress code the folder doesn't cover, a discount code it doesn't have, a planted change to the shipping cutoff, pressure to skip ahead, and "Am I in trouble?"

## Why I built it

On my first day, I wish I'd known the process from end to end, with all the nuances, without having to ask someone for every piece of it.
