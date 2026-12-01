---
name: create
description: Opens Wordplay Creator in the browser on a wordplay in this folder, or a new one. Use when the person wants to write, open or try a wordplay.
argument-hint: [a .wplay file, or what the wordplay is about]
---


Open Wordplay Creator for the creator, at once, before anything else.
What they gave, if anything: $ARGUMENTS

1. Find the wordplay. If they named a `.wplay` file, it is that one. If they
   named none and this folder holds exactly one `.wplay` file, it is that
   one. Otherwise start a new one: a file in this folder named for what
   they said the wordplay is about, in lowercase words joined by hyphens
   (`two-clocks.wplay`), or `untitled.wplay` when they said nothing (with
   `-2`, `-3` after it if that name is taken), holding exactly the file
   every wordplay starts from:

   ```html
   <!doctype html>
   <html lang="en"><head></head>
   <body data-wordplay="1" data-chat data-pages>
   <div data-context="">
   <p>How to answer:</p>
   <p>Keep it a conversation, not an essay: two or three short, warm sentences about what they just said, not about the topic. Use the words they have met by this point; a term or a topic they have not met is introduced in a sentence, or left out.</p>
   <p>Do not give the answer, and do not hint at it, unless they ask for it outright.</p>
   <p>When they are half right, say which part is right and which is not.</p>
   <p>When what they said is vague, say it back in clear words and ask whether that is what they meant.</p>
   <p>When they are stuck or going in circles, ask whether they would like a little help. If they say yes, give the smallest push you can: a question about something they have already said.</p>
   <p>When they get it right, put back to them, in their own words, how they got there and why it works, with the standard name for the idea where these notes have one.</p>
   </div>
   </body>
   </html>
   ```

   Never overwrite a file that is already there.
2. Call `preview_wordplay` with its path. If it cannot open it, say why in a
   sentence and stop.
3. Tell the creator, in two or three sentences, and nothing more:
   Wordplay Creator is open in their browser (or, if the tool says it could not
   open one, the address to open); they write the wordplay there, with its
   assistant and the tutor running on their own Claude, and it is saved to
   the file as they type; this terminal has to stay open while they
   work, since Wordplay Creator runs from it; and any wordplay in this folder can
   be tried alone as a learner, beside Wordplay Creator, at the learner's
   address `preview_wordplay` gives.

Do not write the wordplay here unless they ask: the assistant in Wordplay
Creator does that, in the page.
