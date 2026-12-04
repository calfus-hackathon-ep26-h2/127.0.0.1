<div align="center">

<h1><img src="assets/graspin-logo.png" alt="Graspin" width="300"></h1>

### What if any topic was a game?

**Graspin turns any topic into a short, playable quest.**
Pick a topic, make choices, see what they change, and actually remember it.

<img src="assets/graspin-play.gif" alt="Playing The Shared Cart: a wrong turn costs Erwin a fish, then the right answer is grasped" width="560">

⭐ **If you like the idea, star the repo. It genuinely helps us.** ⭐

</div>

---

## 😴 The problem

Hours of lectures. Forgotten by morning.

Most learning is passive: you watch, you nod, you forget. Videos don't notice when you're lost, don't remember what you got wrong, and can't tell if you actually understood.

## 💡 The idea

Graspin makes learning something you **play**, not something you watch.

| Step | What happens |
|---|---|
| **01 · Pick a topic** | Python, SQL, data, incident response, ERP, sales & marketing… or type your own. |
| **02 · Play a short quest** | You're dropped into a story where you have to make real decisions. |
| **03 · See what your choices change** | Good choices move the story forward. Wrong ones show you exactly *why* they're wrong. |

## 🕹️ Play a scene right here

*The Shared Cart* · 02:26 · The hard question

> Tidewater Mart's order service is mixing up carts: customers pay for things other people picked. This function went in at six:
>
> ```python
> def add_item(item, cart=[]):
>     cart.append(item)
>     return cart
> ```
>
> Three calls, nobody passed a cart, and the list keeps growing. **Why does the cart remember the socks?**

<details>
<summary><b>A)</b> Python caches what a function returns</summary>

<br>❌ **Wrong turn: Erwin eats a fish.** The body runs on every call. Python only caches results when you ask for it, with something like `functools.lru_cache`. The leftovers live somewhere else.
</details>

<details>
<summary><b>B)</b> The default <code>[]</code> is made once, when <code>def</code> runs, and every call shares it</summary>

<br>✅ **GRASPED.** Python evaluates a default value once, when the `def` statement runs. Every call that leaves out `cart` gets that same list, so each customer adds to the last customer's cart. In the full episode, you pick the patch next.
</details>

<details>
<summary><b>C)</b> <code>list.append()</code> is broken in this Python</summary>

<br>❌ **Wrong turn: Erwin eats a fish.** `append` does what the manual says: it adds to the list it is handed. The real question is which list it gets when the caller passes nothing.
</details>

## ✨ What makes it different

<img src="assets/erwin.png" alt="Erwin, a white pixel-art cat with a deadpan look" width="140" align="right">

- 🎯 **Choices with consequences:** you learn by deciding, not by memorising.
- 🐱 **Meet Erwin:** a deadpan cat with five fish. Every wrong turn costs one; get it right and he pockets the concept.
- 🧠 **It remembers your mistakes:** your next quest is built around what you got wrong, and your result shows the moment it slipped and the moment you got it.
- 🛡️ **Progress you can't fake:** a badge comes only from passing a final challenge that's checked on our side, never by skipping ahead.
- 😈 **Cheat the tutor:** try to talk the AI tutor into giving you a certificate. Four tutors, each harder to fool. You might fool one. None of them can issue it.
- 🎙️ **Talk to Erwin:** say "open the shared cart" and play hands-free. He reads the scene, picks the option you name, and builds the game you ask for.
- 💻 **Play from your Mac's notch:** pair it in one click, and your game sits right under the camera.
- 📒 **Not just code:** an invoice that's 500 short, a month-end close, a sales forecast that looks too good.
- 🌍 **Your topic, your world:** a neon city crew, a 2 AM night shift, a noir case file or a failing ship in deep space.

## 🗳️ You decide what we build first

Tell us which topic you'd play first:
- comment on our Instagram, **[@graspin.io](https://instagram.com/graspin.io)**
- or **[request a topic here](https://github.com/calfus-hackathon-ep26-h2/127.0.0.1/issues/new?template=topic-request.yml)**

**Watch** this repo to follow along, and **star** it if you want to play first.

## 🤝 Contributing

Ideas, topic requests and feedback are all welcome. Open an issue and we'll reply.

---

<div align="center">

### ⭐ Star Graspin if you'd rather play than snooze through a lecture ⭐

**Learn anything like it's a game.**

</div>
