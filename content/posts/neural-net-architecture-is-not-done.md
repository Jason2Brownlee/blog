---
date: '2026-12-21T07:08:36+11:00'
title: 'Neural Net Architecture Is Not Done'
---

I was chatting with someone about where AI is going. We agreed the models will keep getting better, faster and cheaper. Where we differed was why.

My argument: **we still have better architectures to find.** Not just more scale and more tricks on what we have, but fundamentally better ways to wire these things up.

The example I keep coming back to is the CNN.

Take a convolutional network and don't train it. Random weights, straight out of the initializer. It still does something useful with images. Basic processing, edges, textures, structure. The architecture alone gets you part of the way, because it bakes in the right assumptions about the problem (locality, translation invariance, hierarchy). It just *fits* images.

Then training takes it the rest of the way. Then you get things like ResNet, where a small change to the architecture, the skip connection, suddenly lets you go much deeper and everything gets better. Architecture was doing the heavy lifting the whole time.

I think it was this paper back in the day that stick in my mind: [Deep Image Prior](https://arxiv.org/abs/1711.10925).

Now look at the transformer. It's amazing. I'm not arguing that. But it feels like brute-force attention to me: everything looks at everything (low bias), and we pay for it with enormous compute and enormous data. It works, and it works spectacularly. It doesn't feel like the final answer, or even an elegant one.

What would the CNN moment for language and reasoning look like?

My guess is an architecture where thinking, reasoning, planning and so on aren't bolted on afterwards with prompting tricks, RL and scaffolding. They just *happen* as a consequence of the structure, the same way image processing falls out of convolutions. The architecture has the right inductive biases for thought, so thought is cheap.

Maybe it's a higher-order architecture, something that operates on structure above tokens and layers. I don't know what it is.

I don't know when, either. But I'm fairly confident we'll find it. The search space is huge, we've explored a tiny corner of it, and every time someone has found the right fit between structure and problem, the gains have been far bigger than anyone expected.

Right?
