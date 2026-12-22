---
title: Threads Documentation
header_text: Threads Documentation
header_url: "/penguinmod/threads_extension/docs/"
---
[← Back to Threads Home](/penguinmod/threads_extension)


### Pages
- [Reference Manual](reference.html)
- [Dev Notes](dev_notes.html)

### Table of Contents
- [General](#general)
  - [Stacks & Threads](#stacks-amp-threads)
  - [Sequencer Basics](#sequencer-basics)
  - [Creating Threads](#creating-threads)
  - [Sequencer Time Units](#sequencer-time-units)
  - [Warp Mode ("Run Without Screen Refresh" / "All At Once")](#warp-mode-run-without-screen-refresh-all-at-once)
  - [Redraw Conditions, Graphics Updated, & Turbo Mode](#redraw-conditions-graphics-updated-amp-turbo-mode)
  - [Monitor Threads](#monitor-threads)
  - [Executable Hat Threads & Predicate Steps](#executable-hat-threads-amp-predicate-steps)
  - [Hat Block Restarting](#hat-block-restarting)
  - [Full Timeline of a Frame](#full-timeline-of-a-frame)

{% capture content %}
TO-DO: Add more animations/examples

TO-DO: Write these sections:
- Threads Extension
  - Thread Type (reporter bubble formatting, `toString` and `toJSON` behavior, serialization, etc.) **(actually probably put this in reference manual)**
  - Thread Variables
  - Atomic Loop Blocks
  - Broadcast Blocks
  - Common Patterns (thread manager, `data` thread variable when creating a new thread, `__label__` thread variable, etc.)
- Vanilla Block Reimplementations
  - Vanilla Loop Blocks
  - Vanilla Broadcast Blocks
  - Vanilla New Thread Block
  - Vanilla All At Once Block
- Threads Block Reimplementations
  - Broadcast Blocks
  - Atomic Loop Blocks
{% endcapture %}
{% include admonitions/note.md content=content %}



## General

Documentation in this section applies to threads and the sequencer in general, not just with the Threads extension.


### Stacks & Threads

PenguinMod code is made of "stacks", also called "scripts". A stack is a group of code blocks that all are connected to the same hat block. If you drag a hat block in the editor with your mouse, all blocks that are in the same stack as it will move as well.

A "thread" is an _instance_ of a stack. Whenever a stack runs, it is being run by a thread. You can imagine it as an invisible object that causes the code of a stack to run, stepping through its blocks one at a time. (Well, actually, multiple at a time, but we will get to that in the next section).

Each thread has a specific "target" running it; a "target" is a sprite or clone. For example, if two clones are both running the `when I start as a clone` stack, you have two threads on that stack, one with each clone target. If you have a `when @blueFlag clicked` block running normally in the stage, you have one thread on that stack, with the stage target.

<video alt="Figure 1" src="assets/Stacks & Threads - Figure 1.mp4" width="480" controls></video><br>
_Figure 1_

When custom blocks are executed, they do not create a new thread. They are executed by the same thread running the stack that calls them.

<img alt="Figure 2" src="assets/Stacks & Threads - Figure 2.gif" width="480"></img><br>
_Figure 2_


### Sequencer Basics

The "sequencer" is an internal system of PenguinMod that manages different threads running simultaneously.[^1] The way it does this is not actually by running them in parallel, but rather by alternating between threads, stepping them through some of their code, then moving on to the next thread.

There is a list called the "thread queue" or "threads array", which contains all running[^5] threads. Every time the sequencer performs a "tick", it will "step" each thread in the queue once in order. A "step" means that the thread will execute some code blocks until it hits a "yield". Then, next time that thread is stepped, it will continue after the yield right where it left off.

Some of the most common blocks that yield are:
- All loops yield once at the end of each loop.
- `wait [TIME] seconds` yields once and then yields repeatedly until `TIME` seconds have elapsed.
- `wait until <CONDITION>` yields repeatedly until `CONDITION` is true.
- `broadcast (MESSAGE v) and wait` yields repeatedly until all threads started by the broadcast have stopped.

<video alt="Figure 1" src="assets/Sequencer Basics - Figure 1.mp4" width="480" controls></video><br>
_Figure 1_

In figure 1, notice how the sequencer alternates between the running threads, and steps each of them once. A tick is one full alternation where both thread 1 and 2 are stepped. If this code were to be run in realtime, you would never see the small sizes. This is because PenguinMod only draws frames between ticks, and thread 2 is always stepped last at the end of every tick, so the only frames you see are the ones right after thread 2.

Also notice how on each step, the thread instantly advances to the next `wait [1] seconds` block, instantly executing the `set size to [SIZE]%` block in the process. This is the step continuing until it hits a yield. The `wait [1] seconds` block yields, so each step ends during the execution of this block, pausing that thread until it is stepped again.

Finally, notice how there are some ticks of inactivity, where even though the threads are stepped, the pointer doesn't move and is still on the `wait [1] seconds` block. This is because as previously mentioned, that block yields _repeatedly_, meaning that not only does it end a step once, but it will also immediately end multiple steps that come after it, in this case until 1 second has elapsed.


### Creating Threads

Threads can be created in a few ways, but every normal method of creating a thread will always add the thread to the _end_ of the thread queue, with the exception of [hat restarting](#hat-block-restarting).[^8]

The most common method of creating a thread is through an "event" hat block being triggered. These are hat blocks that are triggered directly by external events, such as `when @blueFlag clicked`, `when I receive [MESSAGE v]`, and `when I start as a clone`.

"Predicate" hat blocks also create threads, but they work by checking a condition repeatedly until it is true; this is explained more in detail in [a later section](#executable-hat-threads-amp-predicate-steps).

Note about terminology.[^9]


### Sequencer Time Units

There are three important time units when discussing the sequencer; the first two have already been discussed in the prior sections:

| Unit  | Description                                                                 |
|-------|-----------------------------------------------------------------------------|
| Step  | A single execution of some blocks of code by a thread, stopping at a yield. |
| Tick  | A full cycle where every thread is stepped once.                            |
| Frame | One or more ticks that occur in the same rendering pass.                    |


### Warp Mode ("Run Without Screen Refresh" / "All At Once")

"Warp mode" is enabled for all code inside "Run without screen refresh" custom blocks and `all at once {SUBSTACK}` blocks. If you understand the above sections, hopefully warp mode becomes quite simple to understand: Warp mode disables all yields.[^6][^7]

This has the effect of allowing loops to continue all within the same step, only moving on to the next thread (and ultimately the end of the frame) once warp mode is disabled. It also means that using blocks that normally yield repeatedly, such as `wait [TIME] seconds` or `broadcast (MESSAGE v) and wait`, with warp mode enabled, will crash your project because the yields are ignored, turning them into an infinite loop. In reality, the warp timer[^7] prevents this from actually happening, but that is a failsafe that should never be relied upon.


### Redraw Conditions, Graphics Updated, & Turbo Mode

A graphical frame may span multiple ticks. The way the sequencer determines how many ticks to perform each frame is as follows:

- Ticks will keep being executed as long as all the following are true:
  - There are running[^12] threads in the queue.
  - Less than 75% of the frame time has elapsed. The timer that detects this is called the [work timer](reference.html#codework-timercode--gt-number).
  - The "graphics updated" flag is false (this requirement is removed if turbo mode is enabled).

There is a flag called "graphics updated" by this documentation[^4] that will stop any more ticks from executing in the frame once it is set to true. It is reset to false before every frame, so setting it to true will only affect one frame.

Graphics updated is set to true by most blocks that affect graphics, such as the show/hide blocks, set costume blocks, and motion blocks. What this means in practice is that any time one of these blocks executes, no more ticks will execute that frame, and if one of these blocks is in an infinite loop, _every_ frame will have only one tick. This is because every tick will step that loop and cause graphics updated to be set to true, preventing further ticks until the next frame. This is a very common pattern, and is why you often see loops in projects seem to run once per frame.

Because turbo mode disables the graphics updated check, what this effectively means is that with turbo mode enabled, PenguinMod will always run as many ticks as it can each frame before the time runs out. For example, this causes loops to run many times per frame, instead of the common behavior of 1 loop per frame caused by graphics updated being constantly set to true.


### Monitor Threads

Variable monitors and other monitors (the little displays that appear on the stage when you enable a checkbox in the block palette) actually run their own threads to update their values.

Before each _frame_, every monitor creates a monitor thread and adds it to the end of the thread queue. This means that the monitor threads will step after every existing thread steps. When a monitor thread steps, it computes the monitor's value, updates it, and completes.


### Executable Hat Threads & Predicate Steps

Some hat blocks called "predicate" hat blocks will determine when they should run by checking a condition called a "predicate" over and over. This is in contrast to "event" hat blocks, which are triggered to run by an external event. Generally, I tend to avoid using predicate hat blocks in my projects due to the odd behaviors you're about to read about.

The way these predicates are checked is through "executable hat threads". Every _frame_, an executable hat thread is created for every predicate hat block (this is odd because you would expect it to be every tick, but instead it is tied to the rendering cycle).

Probably the weirdest thing in the whole sequencer is that these threads are created and added to the end of the thread queue before the first tick of the frame even starts, and are actually _stepped once_ immediately after creation. This means that executable hat threads may be stepped _twice_ in the same frame, even if that frame only has one tick; they are stepped once right after creation, and then again when they have their turn in the queue during a tick. The initial step right after creation is called a "predicate step".

Predicate steps always just run the hat block itself to check the predicate, and then yield. If the predicate was false (the stack should not run), the thread also completes, otherwise it stays in the running state, and will go on to execute the blocks below the hat later. Because predicate steps only run the hat itself, user code blocks can only be run by a predicate step if they are inputs to the hat block, because the inputs are evaluated every time the predicate is checked. For example, you may use the `when <condition>` predicate hat with a custom block `<condition>` that performs whatever action you want, and that action will be performed by a predicate step.

Finally, predicate hat blocks actually fall into two subcategories: edge-activated predicate hats and non-edge-activated predicate hats. Edge-activated hats have their executable hat threads created earlier in the frame, and therefore also their predicate steps are earlier. Also, edge-activated hats will only keep their thread running after the predicate step if not only the predicate is true, but it was false on the last check (basically they only run their code once as the predicate transitions from false to true).


### Hat Block Restarting

Some hat blocks are "restartable" and some are "non-restartable". This determines the behavior when a new thread tries to be created on the hat block's stack, but the target already has a running[^3] thread on that stack.[^10]

If the hat block is restartable, the existing thread becomes orphaned (removed from the thread queue outright) and the new thread takes its place in the queue. The old thread is also considered in "limbo" here, which is a special case of being orphaned where the status is still running, despite the fact that the thread will no longer run due to not being in the queue. An interesting case is where the _current_ thread becomes orphaned; in this case, the current step will complete, even though the current thread is no longer in the queue. Also, because it is still stepping, it is not considered limbo in this case.

If the hat block is non-restartable, creating the new thread simply fails.

This also applies to predicate hat blocks and executable hat threads; if restartable, any existing threads on the stack will become orphaned every frame as the executable hat thread is created. For this reason, restartable predicate hats are only really useful if the code under them completes in under a frame, and consequently these types of blocks practically never exist.


### Full Timeline of a Frame

1. `FRAME_START` phase
    1. Create [executable hat threads](#executable-hat-threads-amp-predicate-steps) for edge-activated predicate hats (and add to end of queue).
    2. Perform predicate steps for edge-activated predicate hats.
    3. Reset ["graphics updated"](#redraw-conditions-graphics-updated-amp-turbo-mode) flag to false.
    4. Create monitor threads.
2. `BEFORE_EXECUTE` phase
    1. Create executable hat threads for <i>non-</i>edge-activated predicate hats (and add to end of queue).[^11]
    2. Perform predicate steps for <i>non-</i>edge-activated predicate hats.
3. `EXECUTION` phase
    1. While there are running[^3] threads, the work time has not been exceeded, and graphics updated is false (or turbo mode is on), perform ticks:
        1. Step each thread in the queue once in order.
        2. Orphan all completed threads and threads with no blocks left to execute.
4. `FRAME_END` phase
    1. Render the frame to the screen.

The Threads extension adds a [runtime phase](reference.html#coderuntime-phase-statusformat-vcode--gt-number--string) block to check which of the above phases the engine is currently in. The `FRAME_END` phase should never execute user code, so it will only return one of the first three phases in practice.



[^1]: Technically pseudo-simultaneously.

[^2]: This can be retrieved with the [`(threads)`](reference.html#codethreadscode--gt-arraythread) block in the Threads extension.

[^3]: Status set to ["running"](reference.html#codestatus-statusformat-v-of-threadcode--gt-number--string) and in the [threads array](reference.html#codethreadscode--gt-arraythread).

[^4]: Internally the flag is called `runtime.redrawRequested`.

[^5]: Threads that have just completed this tick are also in the threads array.

[^6]: Yields performed by the Threads extension are never ignored, but all other yields should be.

[^7]: In the event that a frame has not been drawn for quite some time (about 0.5 seconds), warp mode is bypassed and a yield is performed anyway to prevent the editor from crashing. This safety mechanism is called the "warp timer" and may be disabled at your own risk in the PenguinMod project settings.

[^8]: The Threads extension allows creation of threads in places other than the end of the thread queue.

[^9]: What I'm referring to when I talk about "event" and "predicate" hat blocks are the internal block types `Scratch.BlockType.EVENT` and `Scratch.BlockType.HAT` respectively.

[^10]: Threads created by manually clicking the stack in the editor are ignored when checking for existing threads, and so can coexist with natural threads.

[^11]: This step is actually performed directly by the extension that adds the hat block in question, and so is not guaranteed to be performed exactly here, or even at all. However, this is the officially recommended implementation for extensions with non-edge-activated predicate hats to use.

[^12]: Status set to ["running"](reference.html#codestatus-statusformat-v-of-threadcode--gt-number--string).
