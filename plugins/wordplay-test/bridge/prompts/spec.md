{{!--
THE .WPLAY FORMAT: THE ONE PLACE IT IS DEFINED

Wordplay's site serves this file at /format and /format.md, and the guide
an agent reads to write a wordplay includes it.
The parser in packages/format/src implements it; spec.test.ts fails when
the two disagree (docs/wordplay-format.md, "How it works"). The numbers in
double braces come from packages/format/src/limits.ts. This file states
the format and nothing else: the decisions behind it and its history are
docs/wordplay-format.md.

Licensed under Apache-2.0 with the rest of packages/ (packages/LICENSE).
--}}
# The `.wplay` format

Version 1.

## Scope

A wordplay is one HTML file that a learner works through in conversation
with a tutor: a language model that holds the creator's notes and
answers by them. The file holds what the learner sees, the
moment each part of it appears, and the notes only the tutor reads. This
document defines the file and what a host that runs it must do. It has
two halves: the standard, which every host follows, and what Wordplay's
own site adds, which another host may ignore.

## Words

| Word | Means |
|---|---|
| wordplay | One `.wplay` file |
| learner | The person working through it |
| creator | The person who wrote it |
| tutor | What the learner talks to |
| host | What runs the file: Wordplay's site, or another |
| conversation | One learner's run through a wordplay, with the tutor |
| turn | One message from the learner and the tutor's reply to it |
| page | The document as the learner sees it, scripts included; where `data-pages` (What Wordplay adds) shows its sections one at a time, also each section |
| block | One thing on the page as the tutor reads it, a line each: a paragraph, a picture, a field, a chat, an element of the creator's own ("Reading the page") |
| field | An `<input>`, `<select>` or `<textarea>`; under Sharing, also one named value a learner shares |
| element of the creator's own | An element the host cannot read itself, made by the creator's script: a drawing, a game, a control with a script |
| notes | The creator's notes for the tutor, each a `data-context` element |
| condition | The moment at which an element appears, in prose (`data-expect`) |
| part | Any element the learner sees that carries a condition |
| given | Shown to the learner |
| waiting | Not given, with its parent given: its condition is being judged |
| chat | Where the learner talks to the tutor, drawn by the host |
| command | Something a block does that the tutor may call (`data-command`) |
| store | What a block's script keeps with the conversation (`store(id)`, "Scripts") |
| stand-in | A hidden copy of a part not yet given, keeping its room and none of its words |
| calculator | A calculator with units that Wordplay's site draws on a field or a chat |
| calculator key | A key on a calculator, a `<data data-key>` element |
| accessible name | What a screen reader calls an element: its `aria-label`, its `<label>`, or its text |
| live region | An element marked `aria-live`, whose changes a screen reader announces |

## Conformance

The file and the host are the two things this document places
requirements on. A requirement says *must*; a permission says *may*; the
rest describes. Examples, and the list of an example's parts under it,
are not requirements.

## The file

A `.wplay` file is an HTML document. Three attributes make it a wordplay,
two describe what the host cannot read itself, two give a command the tutor
may call on a block, and one names a block:

| Attribute | Where | Value | Means |
|---|---|---|---|
| `data-wordplay` | `<body>` | `"1"`, the version | This document is a wordplay. |
| `data-context` | A `<div>` directly in the `<body>` | None | The creator's notes for the tutor. Never shown on the learner's page. |
| `data-expect` | Any element the learner sees, or a calculator key | The condition, in prose | The element is given once the condition holds. |
| `data-description` | The outermost element of a block the host cannot read itself: an element of the creator's own | What it is and how it can change, by the learner, its script or the tutor, in prose | All the tutor reads of the element. At most {{maxDescription}} characters. |
| `data-state` | The same element | What it shows now, in prose | Its script rewrites it whenever that changes; the file's value is where it starts. At most {{maxState}} characters. |
| `data-command` | An empty `<data>` inside a block with an `id` | A name and its parameters' names: `setLength(m)` | A command of that block the tutor may call; its `title` says what it does, at most {{maxCommandDoes}} characters. |
| `data-when` | The same `<data>` | When the tutor calls it, in prose | Read by the tutor with the command. At most {{maxCommandWhen}} characters. |
| `data-name` | Any block | A few words | What the chat calls the block, in place of its accessible name: "The tutor changed Diagram". At most {{maxName}} characters. |

Everything else is HTML, shown as HTML, written so that a screen reader
can read it: every control has an accessible name, and what changes while
the learner works is in a live region. The `<head>` holds what any
document's does. A relative URL resolves against the file's own address,
so a picture or a sound sits beside the file. A host must ignore an
attribute it does not know and show the element as HTML.

A stylesheet the page switches on or off as it runs is switched by its
`media` or by a class its rules name, never by `disabled` or by setting a
link's `href`: a host may keep the creator's sheets apart from its own,
but a sheet a script switches stays where the creator put it.

The learner talks to the tutor in a chat the host draws; where it draws
it, and how many, is the host's.

## Parts

**One rule.** A host must give an element with a condition once its
condition holds, and not before. Until then it is not given and takes no
room, but for a stand-in (Privacy), and nothing of it or inside it reaches
the browser. An element without a condition is given
with its parent. The `<body>` is always given. A
part given stays given for the rest of the conversation.

**Order.** A condition is judged once the element's parent has been given,
and not before. Conditions do not wait for one another otherwise: a part
the learner never reaches holds up nothing after it. Two parts that must
come one after the other nest, or the later one's condition says what it
follows.

**The condition.** `data-expect` holds the moment in prose, as the creator
would recognize it in the conversation. It holds when the tutor judges
that it has, or when a script says so (`met`, under Scripts). The tutor
judges conditions at each turn, from the conversation and the page as it
reads them then; a change on the page alone starts no turn, so a page that
must give a part on its own calls `met`.

**Ids.** A part with no `id` is numbered in document order, `r1`, `r2`, and
so on; one with its own `id` goes by that id alone and still uses up its
number, but a `<section>` with its own `id` uses none: in the Example below,
`stuck`, an `<aside>`, uses `r1`, so the next part is `r2`. Notes are
numbered in document order, `c1`, `c2`, and so on, and one with its own `id`
goes by that id alone, still using up its number. The tutor and scripts name
a part by its id.

**No steps.** A part is given and that is all: a wordplay has no steps,
no progress and no end.

## Notes

An element marked `data-context` holds the creator's notes for the tutor,
in prose: what the learner is taken to know, the facts, the answers, and
for each moment the creator prepared for, what to accept and what to say,
the moment written in front of its note ("When they ask why 4 is the bad number:
..."). A note may tell the tutor what to write on the page and when.

Notes directly in the `<body>` are about the whole wordplay. The tutor
reads them from the start, with inline markup kept.

Notes anywhere else but directly in a chat (What Wordplay adds), on an
element other than a `<div>`, or with a condition of their own are each a
mistake a host may report; the host still strips them and still gives the
tutor their text, the condition written in front of them as the moment they
were for.

## The tutor

**Reading the page.** The tutor is sent the page as its blocks, in order, a
line each, a block inside another on the lines under it: a paragraph, a
heading, a list or a quotation as its text, a formula as its source, a
picture as its `alt`, a multiple-choice question as its question, its
choices and what the learner gave, a chat and a `data-pages` page by name;
an element of the creator's own as its `data-description` and its
`data-state`; and under each, its commands, the controls in it by accessible
name, a field with its value. Then what its live regions have announced.
Nothing about how the page is drawn reaches it, and nothing is cut midway: a
description or a state over its limit is a mistake a host may report, and a
state a script writes over its limit is not sent.

**Acting on the page.** The tutor acts on the page only by calling a
command: one a block names, by the block's `id`
(`pendulum.setLength(2.5)`), and `show` on a part waiting
(`r3.show()`), which gives it as its condition holding does. Each
command comes to it as its call, what it does and when to call it; a
block's controls come too, which the learner works and the tutor never
does. Its calls come after what it says, and the page makes them once
its reply has ended, in order, at most {{maxCalls}}, each one's
arguments JSON values. A call the page cannot make (no such block or
command on the page as it is, a script that fails or never answers) is
silent to the learner, and the tutor is told of it at its next turn.

**Any block may have commands**, not only an element of the creator's
own: its `<data data-command>` elements and the script that does them are
inside it. A block with commands that hid itself,
its own `hidden` or `aria-hidden`, is still the tutor's: it reads the block
as hidden by the page and may call its commands, so one can show it again.

**A command is the page's script's to do.** The host fires
`wordplay:command` on the block, `event.detail` holding `name`, `args` and
`reply`; the script that does it calls `event.preventDefault()`, and
`reply(value)` with what came of it, a promise or a value, or throws. A
command no script calls `preventDefault()` on, or that has not answered in
{{commandTimeout}} seconds, failed. What the command changed, the script
writes in the block's `data-state`, and keeps in the block's store
(Scripts), so a page drawn again shows it.

**What the tutor reads at each turn.** First, the same every turn: the
notes; the page as written, every part in it, given or not, each block
named; and each part and calculator key, by id and condition. With each of
the learner's messages, and kept beside it for later turns: what changed on
the page since the last message, and from time to time the whole page again;
what the page told it (`tell`) or announced; what the learner worked out on
a calculator (What Wordplay adds); its calls that failed, at most
{{maxFailures}}. Where a learner is in the wordplay is never in the file: it
follows from the conversation. With no conversation, as with no tutor, a
host gives every part.

## Privacy

A host must strip every element marked `data-context` before anything
reaches the learner's browser. A part must reach the browser only once
it is given, and without its `data-expect`; before that, nothing of it,
or at most its stand-in, kept only for a part directly in a `reserved` or
`fixed` `data-container` (What Wordplay adds).

These requirements are on what a host sends to show a learner the
wordplay. A host may also give the file itself, whole, as a download a
person asks for; Wordplay gives it to every person who can open the
wordplay's page.

## Scripts

A script in the file runs in the learner's browser as on any page. Before
the body is read, the host puts one frozen object on the document,
`document.wordplay`:

| Member | Does | At most |
|---|---|---|
| `met(id)` | Says that part's condition holds: the host gives it. An id not waiting is ignored. The host records that the page's script gave it, apart from the parts the tutor gave. | |
| `tell(text)` | Sends the tutor the text at its next turn. A live region is read to the learner too; this is not. | {{maxAnnouncement}} characters |
| `say(text, chat?)` | Sends a message as the learner, in the host's chat; a host with more than one takes `chat`, a chat's accessible name. The tutor answers now and is told the page sent it. Returns a promise of the reply's text, once it ends; refused, it rejects with an error saying why. | {{maxSaid}} characters, {{maxPageSays}} a minute |
| `store(id)` | The block's own store, kept with the conversation: `get(key)` the value kept, or `undefined`, there before the first script runs; `set(key, value)` keeps a JSON value; `delete(key)`. A `set` past the page's limit is dropped, with a warning in the console. | {{maxKept}} bytes of JSON, as UTF-8, for every store of the page |

**`wordplay:met`** fires on a part as it is given, bubbling, with its id
in `event.detail.id`, and again for each part already given when the
page is drawn, in document order. **`wordplay:command`** fires on a block
when the tutor calls one of its commands (Acting on the page).

**The page's state is the conversation's.** The host keeps which parts
have been given, each control's value, typed, checked or chosen, by its
`id`, else its `name`, else its accessible name, and, with `data-pages`,
which page is open. Drawing the page again, it sets them back and fires
`input` and `change` on each. What lives only in a script's variables,
the script keeps in its block's store, a key a value, and draws from on
load:

```js
// A pile, the block <div id="pile">, taken from by its button or by the tutor.
const store = document.wordplay?.store("pile");
let left = store?.get("left") ?? 21;
const pile = document.querySelector("#pile");
const take = (n) => {
  left = Math.max(0, left - n);
  store?.set("left", left);
  pile.querySelector("output").textContent = left;
  pile.dataset.state = `${left} left`;
  if (left === 0) document.wordplay?.met("emptied");
};
pile.querySelector("button").onclick = () => take(1);
pile.addEventListener("wordplay:command", (event) => {
  if (event.detail.name !== "take") return;
  event.preventDefault();
  take(event.detail.args[0]);
  event.detail.reply(left);
});
take(0);
```

The stores belong to one conversation: starting over starts from the
file. The tutor never reads them; it reads the page's blocks.

Opened as plain HTML, a page has no `document.wordplay`, so a script
writes `document.wordplay?.met("solved")`. A host may add members of its
own, which a script tests for: `document.wordplay?.share?.(…)`. A script
is readable by the learner: a secret goes in `data-context` or behind a
`data-expect`, never in a script.

## Example

From *The game from Marienbad* (`data-chat`: What Wordplay adds):

```html
<!doctype html>
<html lang="en">
<body data-wordplay="1" data-chat>

<div data-context>
  <p>The game is Nim with one row. The computer plays perfectly.</p>
  <p>When they say the trick is to always take 1: it beats a careless player
  and loses to the computer. Ask what happens from 4.</p>
  <p>When they ask why 4 is the bad number: from 4, any move leaves 1, 2 or 3,
  and the opponent takes the rest.</p>
  <p>When they ask whether it works when the last stick loses: everything
  shifts by one, 1, 5, 9, 13, 17, 21.</p>
</div>

<section aria-label="One row, small steps">
  <p>There is only one row of 21 matches. On your turn you take 1, 2 or 3. The
  player who takes the last match wins. You go first. Play a few games, look
  for a pattern, and tell your tutor your idea.</p>

  <div class="matches" role="group" aria-label="21 matches. Take 1, 2 or 3."
    data-description="A row of matches. The learner clicks a match to take it and the
    ones after it, 1 to 3, then the computer takes its turn, playing perfectly."
    data-state="21 matches left, the learner's turn">…</div>
  <p aria-live="polite">Your move.</p>
  <button>Start again</button>

  <aside id="stuck" data-expect="they have lost three games in a row">
    <p>Try a smaller game first: who wins with 4 matches on your turn?</p>
  </aside>
  <script>
    // The game writes its state as it plays, and calls gameOver at the end of each game.
    let lost = 0;
    function gameOver(won) {
      lost = won ? 0 : lost + 1;
      if (lost === 3) document.wordplay?.met("stuck");
      if (won) document.wordplay?.tell("They beat the computer from 21 matches.");
    }
  </script>

  <section aria-label="One row solved"
    data-expect="they say, in their own words, always leave a multiple of 4">
    <p>You found the winning strategy.</p>

    <p><strong>Exercise.</strong> On <em>Fort Boyard</em>, candidates play this
    game against the Master of Time. 21 sticks, take 1, 2 or 3, the candidate
    goes first, and the player who takes the last stick <strong>loses</strong>.
    What is the strategy now? Can the candidate win at all?</p>

    <div class="matches" role="group" aria-label="21 sticks. Take 1, 2 or 3. The last stick loses."
      data-description="The same game, where taking the last stick loses."
      data-state="21 sticks left, the learner's turn">…</div>
    <p aria-live="polite">Your move.</p>

    <section aria-label="Fort Boyard solved"
      data-expect="they say the candidate cannot win from 21">
      <p>Right: 21 is one more than a multiple of 4, so the Master of Time
      always wins.</p>
    </section>
  </section>
</section>

</body>
</html>
```

The matches and the script that plays the game, calling `gameOver` after
each game, are left out (`…`). Opened as plain HTML, with no host, a browser
shows the whole file, notes and parts included. Its parts, after its notes,
each with its condition after it:

```
notes c1 "The game is Nim with one row. The computer plays perfectl…"
part stuck  ── expect: they have lost three games in a row
part r2 "One row solved"  ── expect: they say, in their own words, always leave a multiple of 4
└── part r3 "Fort Boyard solved"  ── expect: they say the candidate cannot win from 21
```

## What Wordplay adds

The above is the standard. Wordplay's site adds what follows; another host
may ignore all of it, and the file is then its HTML: one page, math as its
source, `data-key` elements shown as their text, and no stand-ins. Nothing
Wordplay adds is drawn unless the file asks: a wordplay with none of it is
its HTML, shown on the site as a page of text.

| Word | Means |
|---|---|
| main chat | The chat the site draws beside the whole page, the body's (`data-chat`) |
| chat in the page | A chat the site draws inside the page, at a `<div data-chat>` |
| box | Where the learner writes a message in a chat |
| declaration | A `<body>` attribute with no value, asking for something drawn around the page |
| shape | What a wordplay is made of: a chat, a page, or both ("Shapes") |
| container | A `<div data-container>`: how the parts in it appear |
| publish | Put a wordplay on the site for every learner |
| entry | One learner's value for one wordplay ("Sharing") |
| wall | Every learner's entry for one wordplay ("Sharing") |
| shared block | The file's `<script type="application/wordplay-shared">`: what an entry may hold |
| guest | A learner with no account, known to the site on one device only |
| standing | What the site counts of a wordplay ("Standing") |

**Declarations.** What is drawn around the page is declared on the
`<body>`, each declaration a boolean attribute with no value:

- `data-chat`: the main chat, beside the page.
- `data-pages`: each `<section>` directly in the body without a condition
  is a page, one shown at a time, with links to the pages along the bottom. A
  section with a condition is a part, drawn where it is.

**Shapes.** Three are common, and a creator starts from one:

- Just a chat: `data-chat` on the body and nothing for the learner on
  the page; the body holds the notes and `data-opening`, the tutor's
  first line.
- A page with the main chat: `data-chat` on the body, and the page.
- A page with a chat beside each question: a chat in the page at each,
  with `data-chat` on the body or without it.

A page with no chat at all is its HTML. Anything else is custom: the
creator's own HTML, CSS and scripts, such as a chat marked `data-no-box`
that the creator's own controls write in through `say`. The three, smallest
first:

```html
<!doctype html>
<html lang="en">
<body data-wordplay="1" data-chat data-opening="Two clocks start together. When do they agree again?">
<div data-context>
<p>One clock loses a second a day. They agree again once it has lost twelve hours.</p>
</div>
</body>
</html>
```

```html
<!doctype html>
<html lang="en">
<body data-wordplay="1" data-chat>
<p>Two clocks start together, and one loses a second a day.</p>
<p data-expect="they say the clocks agree once one has lost twelve hours">They agree again after 43,200 days.</p>
</body>
</html>
```

```html
<!doctype html>
<html lang="en">
<body data-wordplay="1">
<p>Two clocks start together, and one loses a second a day.</p>
<div data-chat aria-label="When they agree">
<p>When do they show the same time again?</p>
</div>
</body>
</html>
```

**Links.** With `data-pages`, a link to an id on another page turns to that
page. A link to another wordplay on the site, by its name
(`<a href="sodium-2">`), opens it in place of this one, with a link back above
its title. A link off the site opens in a new tab. A link to a chat in the
page, or to anything in one, opens that chat where it stands, and
`href="#chat"` opens the main chat.

**Chats in the page.** A `<div data-chat>` is a chat with the tutor drawn
in it, named by its `aria-label`, else its first heading. What it holds is
its opening: Wordplay draws it inside the tutor's first bubble, above the
chat's messages, which scroll under it. The bubble is an element of
Wordplay's between the chat and its blocks, so the creator's CSS reaches
them as descendants, not children; a chat holding nothing opens with no
bubble. Every chat of a wordplay, in the page or beside it, belongs to one
conversation: the tutor reads every message in order, knowing which chat
it was said in, and answers in that chat; the main chat, where there is
one, shows every message of every chat in order, those of a chat in the
page under its name. Notes directly in a chat are
about that chat, and the tutor reads them from the start. `say(text, chat)`
says the message in the chat named `chat`; with none, or a name no chat
has, in the main chat; with no main chat, the tutor
reads it and answers, and the learner sees neither. Every chat has its box
to write in, whatever blocks it holds, unless it is marked `data-no-box`:
that chat is drawn by the creator, with no bubble, no messages and no box
of Wordplay's in it; under the creator's own HTML the host draws the label
"AI tutor" and a button that says the tutor can make mistakes, and what
the learner says there is said by the creator's own controls, through
`say(text, chat)`.

**Math.** `$…$` in text is a formula and `$$…$$` one on its own line, drawn
with KaTeX, a library that draws math, except inside `code`, `pre`,
`script`, `style` and fields. The tutor reads the source as written.

**Given parts.** A part not given is not in the page; one given carries
`data-met` set to its id (`data-met="solved"`), so the creator's CSS can
tell whether it has been given, and fires `wordplay:met` (Scripts).

Wordplay's attributes:

| Attribute | Where | Means |
|---|---|---|
| `data-chat` | The `<body>` | The main chat, beside the page. |
| | A `<div>` | A chat with the tutor drawn in it ("Chats in the page"). |
| `data-no-box` | A chat in the page | The creator draws this chat: no box of Wordplay's in it ("Chats in the page"). |
| `data-pages` | The `<body>` | The sections directly in it are pages, one shown at a time. |
| `data-calculator` | An `<input>` | The field has a calculator in its place; the field's value is what it works out (`86.4 s`). Its accessible name is its label. The calculator's keys are the `data-key` elements in the field's `<label>`. The tutor reads what it works out. |
| | A chat | A calculator under the chat, whose `=` puts what it works out in the message. The calculator's keys are the `data-key` elements in the chat. |
| `data-key="…"` | A `<data>` | A key on the calculator of the field or chat it is in, never shown in the page: `number` (its text: `<data data-key="number">24 h</data>`), `constant` (its text the name, its `value` the value: `<data data-key="constant" value="9.81 m/s^2">g</data>`), `unit` (its text a unit: `m/s`), or `function` (a key from the calculator's library, by name). A key with a condition is put on the calculator once it holds, named `k1`, `k2`, and so on when it has no `id`, by its place among all the keys. |
| `data-container="…"` | A `<div>` | How its parts appear: `stack`, one under another in the order they are given, taking no room before; `reserved`, the same, with room kept for all of them from the start; `fixed`, each in its own place, room kept for all of them; `group`, blocks kept together under the one condition of the `<div>`, drawing nothing of its own. |
| `data-person="…"` | Any element | Filled with the learner of the entry its value names, as `person` draws them: `mine`, or the entry's place in `entries`, from 0 ("Sharing"). |
| `data-opening="…"` | The `<body>` | The tutor's first line in the main chat: shown before anything is said, Markdown and math as in any reply, and the tutor is told it. Without it, the host's own line. At most {{maxOpening}} characters. A chat in the page opens with what is written inside it ("Chats in the page"). |

**Containers.** In a `reserved` or `fixed` container, each part directly in
it not yet given has a stand-in: a hidden copy with its class, style and
stylesheet, every letter an `x`, nothing quoted in its stylesheet, nothing
drawn, and no address of a picture or link. It says how much room the part
takes and nothing of what it says; a picture keeps only its `height`. In a
`stack` or `reserved` container, what has no condition comes first, then
the parts in the order they were given.

**The name of a part**, in the chat and in the editor where the site's
creators write, is its
`data-name`, else its accessible name: its `aria-label`, else its first
heading, else its id.

**The calculator's library**, the keys a `function` key may name:

{{keys}}

### Sharing

Each learner has one value kept for a wordplay, their entry, which the
page's script writes. The wall is every learner's entry for that wordplay,
and every learner's page reads it, through these members of
`document.wordplay`:

| Member | Does | At most |
|---|---|---|
| `share(value)` | This learner's entry, any JSON, replacing their last; `null` takes it away. A value the shared block refuses is not sent, with a warning in the console. | {{maxShared}} bytes, {{maxShares}} a minute |
| `shared` | The wall, `{ mine, entries, count, tally }`: this learner's entry; every learner's, newest first ({{sharedEntries}} unless the shared block says); how many in all; and `tally`, for each field the shared block names, `{ [value]: n }` for a choice or boolean field and `{ n, sum }` for a number field, over every entry and not only those sent. An entry is `{ value, at, guest, by?, who?, facts? }`: its value; when it was written; whether a guest wrote it; `"tutor"` when the tutor did; and `who` and `facts` where the shared block asks for them. There before the first script runs. | |
| `person(who)` | An element showing an entry's `who` as the site shows a learner, their picture and name, or "Anonymous" for `null`. | |

**`wordplay:shared`** fires on the document when the wall changes. An
element marked `data-person` is filled with its entry's learner, as
`person` draws them.

What the page shares is the learner's claim, since the page runs in their
browser. `by: "tutor"` (the tutor's judgment) and `facts` (counted by the
site) are not: rank by those where fairness matters.

One optional `<script type="application/wordplay-shared">` bounds an
entry, as JSON, every key optional:

| Key | Means |
|---|---|
| `fields` | The entry is an object of these fields only: `{ "type": "number", "min", "max" }`, `{ "type": "choice", "of": [...] }`, `{ "type": "boolean" }` or `{ "type": "text", "max" }` (at most {{maxSharedText}}) |
| `names` | `true`: each entry carries `who`, its learner's name, handle and picture, `null` for a guest or a learner anonymous by choice |
| `guests` | `false`: a guest may not share |
| `entries` | How many are sent, at most {{maxSharedEntries}} |
| `facts` | `"messages"`: how many messages the learner has sent |
| `tutor` | `true`: the tutor may write a learner's entry as it judges it |
| `tally` | A list of field names (`["guess"]`), each one of `fields`, to total over every entry: for a `choice` or `boolean` field, how many entries hold each value; for a `number` field, how many and their sum. A `text` field cannot be totaled |

The class's guesses, shown once the learner has guessed:

```html
<body data-wordplay="1" data-chat>
  <script type="application/wordplay-shared">
    { "fields": { "guess": { "type": "number", "min": 0, "max": 100 } } }
  </script>
  <label>Your guess <input id="guess" type="number"></label>
  <button id="send">Send</button>
  <p id="guessed" data-expect="they have guessed">The class: <output id="class"></output></p>
  <script>
    const draw = () => {
      const all = (document.wordplay?.shared?.entries ?? []).map((one) => one.value.guess);
      const out = document.querySelector("#class");
      if (out) out.textContent = all.join(", ");
    };
    document.querySelector("#send").onclick = () => {
      document.wordplay?.share?.({ guess: Number(document.querySelector("#guess").value) });
      document.wordplay?.met("guessed");
    };
    document.addEventListener("wordplay:shared", draw);
    document.addEventListener("wordplay:met", draw);
  </script>
</body>
```

### Standing

A wordplay reads where its learner stands on the wordplays it links to,
and on itself:

| Member | Does |
|---|---|
| `standing(name?)` | For a wordplay this file links to, by the name its link uses (`<a href="sodium-2">`): `{ title, readers, minutes, mine }`, its title, how many learners began it (`readers`, each once), its reading time in minutes, and `mine`, `true` once this learner has begun it, else `null`. With no name, this wordplay's own. A name the file does not link to answers `null`. There before the first script runs, and not changed while the page is open. |

A link to a wordplay carries `data-started` once a conversation of this
learner's began it, so a page colors its links in CSS alone. A guest has
`mine` for the conversations of their device. Another host answers
zero counts and `null` for every name.

### Checks

Wordplay reports, and still reads the file, what follows. The file: no
`data-wordplay` on the body; `data-wordplay` or `data-pages` on anything but
the body; a declaration with a value. Notes: the body marked `data-context`;
notes anywhere but directly in the body or a chat, on anything but a `<div>`
(apart from a note on a choice of a multiple-choice question), with a
condition, or holding a control. Conditions: a condition on the body; a
condition empty or over {{maxCondition}} characters; a `<section>` with a
condition and no accessible name; a condition in a wordplay with no chat
anywhere. Chats: unnamed, named as another, named like the box's placeholder
("Chat about …"), or inside notes; a link to `#chat` with no main chat; an
element with the id `chat`; `data-opening` on the body with no main chat,
`data-opening` on anything but the body, or over {{maxOpening}}
characters; `data-no-box` on anything but a chat in the page, or with a
value; a chat with no box that has a calculator, or in a
file whose scripts never call `say`. Commands: `data-command` on anything
but a `<data>`, in no block with an `id`, not a name and its parameters,
named `show`, or named twice on a block; one with no `title` or `data-when`,
or either over its limit; more than {{maxCommandParams}} parameters, or more
than {{maxCommands}} commands on a block; a block with commands whose
scripts keep nothing in its store; a store named for no block's `id`; a
block with commands, or a part, whose `id` a call cannot name, one that does
not start with a letter or `_` or holds anything but letters, digits, `-`
and `_`. Calculators and keys: `data-calculator` on anything but an
`<input>` or a chat; `data-key` on anything but a `<data>`, or of an unknown
kind; a key with no text, outside a calculator, or a constant with no value;
a calculator with more than {{maxKeys}} keys of one kind. Containers:
`data-container` on anything but a `<div>` or of an unknown kind. Ids and
attributes: an id used twice by parts, keys or notes; an attribute at most
two letters from one this document names, or one no longer read; the old
names `document.tutor`, `keep` and `kept` in a script. Elements of the
creator's own: one with no `data-description`, or whose code never writes
its `data-state`; a description or a state over its limit. And a shared
block it cannot read.

Wordplay refuses to publish: no `data-wordplay`, or an unknown version; a
file over the limit; an id used twice by parts, keys or notes; a shared
block it cannot read; and a control with no accessible name in a stretch
where no control has one and there is no live region. A stretch is the
whole page or, with `data-pages`, each page, and what is outside the pages.

## Limits

| What | At most |
|---|---|
| The file | {{maxFile}} characters |
| A condition | {{maxCondition}} characters |
| A description (`data-description`) | {{maxDescription}} characters |
| A state (`data-state`) | {{maxState}} characters |
| One live announcement, or one `tell` | {{maxAnnouncement}} characters |
| What a command does (`title`), when it is called (`data-when`) | {{maxCommandDoes}}, {{maxCommandWhen}} characters |
| A command's parameters; commands on a block | {{maxCommandParams}}; {{maxCommands}} |
| One call's arguments; calls in one reply | {{maxCall}} characters; {{maxCalls}} |
| One `say` | {{maxSaid}} characters |
| An opening line (`data-opening`) | {{maxOpening}} characters |
| What a page's stores keep (`store`) | {{maxKept}} bytes |
| One entry shared (`share`) | {{maxShared}} bytes, {{maxShares}} a minute |
| A shared text field | {{maxSharedText}} characters |
| Entries sent | {{maxSharedEntries}} |
| Keys of one kind on a calculator | {{maxKeys}} |

## Versions

`data-wordplay="1"` is the version this document defines. A file whose
version a host does not know is not a wordplay to it. An attribute the
format drops is no longer read. The format adds no HTML element of its
own, only attributes. The extension
is `.wplay`; editors highlight it as HTML.
