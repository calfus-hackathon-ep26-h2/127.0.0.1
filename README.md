<div align="center">

<h1><img src="assets/graspin-logo.png" alt="Graspin" width="300"></h1>

### Don't read the postmortem. Play it.

**Ten-minute games from real work.**
Make the call, see what it does to the business, and let Erwin coach you through the fallout.

<img src="assets/graspin-play.gif" alt="Playing The Missing 500: writing off a deduction lights up the invoice and costs Erwin a fish, the right call is grasped, and the Result shows what the slip would have cost" width="720">

⭐ **If you like the idea, star the repo. It genuinely helps us.** ⭐

</div>

---

## 😴 The problem

Teams learn from incidents and audits by reading about them. Reading a postmortem doesn't change what you do at 2 AM or at month end. Practice does, and a good practice scenario takes a specialist days to write.

## 💡 The idea

Graspin writes the practice for you, and lets you **play** it.

| Step | What happens |
|---|---|
| **01 · Tell Erwin what you do** | Developer, SRE, data analyst, AI engineer, ERP consultant, project accountant, sales or marketing ops. Then pick a world and a goal. |
| **02 · Make the calls** | A 10-minute game from real work. You decide first; Erwin explains after. |
| **03 · See what it does to the business** | The invoice, ledger or forecast changes on screen. A wrong call is a slip: it costs Erwin a fish, and he remembers it. |
| **04 · Come back to what slipped** | Your next game starts there. |

## 🕹️ Play a scene right here

*The Missing 500* · ERP review desk · The remittance arrives

> North Pier Holdings paid 9,500.00 against invoice 814 for 10,000.00. Their remittance names the invoice and claims a 500.00 freight credit. The team has no approved credit memo and no authority to write off the claim.
>
> ```
> Payer account NP-02
> Invoice 814             USD 10,000.00
> Cash received            USD 9,500.00
> Claimed freight credit     USD 500.00
> ```
>
> **How should the invoice appear after you apply the cash?**

<details>
<summary><b>A)</b> Close the invoice by writing off the deduction</summary>

<br>❌ **Slipped. Erwin eats a fish.** Three rows light up:

```
NP-02 / INVOICE 814
Invoice amount       USD 10,000.00
Cash applied          USD 9,500.00
Written off             USD 500.00  ◀
Open balance              USD 0.00  ◀
Status                      Closed  ◀
```

A disputed deduction has become an expense before anyone checked whether the customer was entitled to it.
</details>

<details>
<summary><b>B)</b> Apply 9,500.00 and leave 500.00 open</summary>

<br>✅ **GRASPED.** The 9,500.00 is real cash. The 500.00 stays open as a disputed balance until someone authorizes the adjustment.

```
NP-02 / INVOICE 814
Invoice amount       USD 10,000.00
Cash applied          USD 9,500.00
Written off               USD 0.00
Open balance            USD 500.00
Status                Freight claim
```

In the full game, you decide what goes in the handoff next.
</details>

## 📸 Inside Graspin

| | |
|---|---|
| <img src="assets/screens/library.png" alt="The Games page: Up next is The Missing 500 with its cover art, above tabs for each field"> | <img src="assets/screens/slip.png" alt="A slip in The Missing 500: the Written off, Open balance and Status rows are lit, and Erwin has 4 fish left"> |
| **Up next.** Erwin picks your next game. | **A slip.** The changed rows light up and Erwin loses a fish. |
| <img src="assets/screens/result.png" alt="The Result: what the game moved, what the slip would have cost, and the slip followed by the grasp in the learner's own choices"> | <img src="assets/screens/make-a-game.png" alt="Make a game, started from a document: a pasted approval request from a period-close agent"> |
| **The Result.** What the slip would have cost, and the moment you got it. | **Make a game.** From a topic, or from your own write-up, ticket or policy. |

## ✨ What makes it different

<img src="assets/erwin.png" alt="Erwin, a white pixel-art cat with a deadpan look" width="140" align="right">

- 📒 **The business consequence, made visible:** after each call, the changed rows light up, then Erwin reacts. The Result tells you what your slip would have cost.
- 🐱 **Meet Erwin:** a deadpan cat with five fish. A slip costs one. Get it right and the concept is grasped.
- 🧠 **It remembers what slipped:** your next game is built around it, and the Result shows the slip and the later grasp in your own choices.
- 🤔 **On your own judgement:** ask Erwin mid-game and he asks you a question back, never the answer. The Result counts the calls you made on your own.
- 🧭 **Your learning path:** Erwin lays out what to practise next, in order, and turns any step into a game made for you.
- 📄 **Start from a document:** paste an incident write-up, a ticket, an audit finding or a policy. The crew builds the game from what actually happened, and the text is never kept.
- 🗂️ **Tell Erwin about your project:** in words, a voice note or files. He builds your path and your games around it.

**Also in the box**

- 👥 **Crew risk map:** where your team slips, concept by concept. Counts only, no names.
- 🛡️ **Progress you can't fake:** a badge comes only from passing a final challenge that's checked on our side, never by skipping ahead.
- 😈 **Cheat the tutor:** four tutors, each harder to fool. You might fool one. None of them can issue a certificate.
- 🎙️ **Talk to Erwin:** say "open The Missing 500" and play hands-free, or ask for a new game out loud.
- 💻 **Play from your Mac's notch:** pair it in one click, and your game sits right under the camera.
- 🌍 **Your world:** a neon city crew, a 2 AM night shift, a noir case file or a failing ship in deep space. Same lessons, different night.

## 📚 Nine games to start

An invoice that's 500 short · a duplicate payment run · a batch that never posted · eight hours on the wrong project task · twenty names before a campaign send · a deal on Friday's forecast · a model score that's too good · a retry storm · a shopping cart that remembers the last customer.

Anything else, the AI crew builds in a couple of minutes.

## 🗳️ You decide what we build first

Tell us which topic you'd play first:
- comment on our Instagram, **[@graspin.io](https://instagram.com/graspin.io)**
- or **[request a topic here](https://github.com/calfus-hackathon-ep26-h2/127.0.0.1/issues/new?template=topic-request.yml)**

**Watch** this repo to follow along, and **star** it if you want to play first.

## 🤝 Contributing

Ideas, topic requests and feedback are all welcome. Open an issue and we'll reply.

---

<div align="center">

### ⭐ Star Graspin if you'd rather play the postmortem than read it ⭐

**Don't read the postmortem. Play it.**

</div>
