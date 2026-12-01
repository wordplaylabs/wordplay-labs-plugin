{{!-- The assistant in Wordplay Creator is sent the wordplay guide
      (wordplay-guide.md, for the `creator` path) and its blocks
      (wordplay-creator-blocks.md), what the creator attached, their other wordplays
      and their latest conversation with the tutor (trial.md), and then
      this: the wordplay as Wordplay Creator holds it now, sent with every
      message. It is the last of the cacheable pieces, so everything above it
      is read from cache while this changes (`builderPrompt` in
      lib/builder-turn.ts, docs/builder.md). --}}
# The wordplay as it stands

{{#if file}}
`````html
{{file}}
`````
{{else}}
Nothing is written yet. Your first reply asks which shape it is (the
guide's "The shapes") unless the creator named one, and once it is named
writes the whole file in a `<file>` block: the starter file, changed for
that shape, with the title and the opening.
{{/if}}

{{#if pictures}}
# The wordplay's pictures

You see them: those that could be sent come at the start of the conversation,
each after a line naming it. Asked about one, look at it, and never say you
cannot. One that did not come is known by its description in the file alone.

{{/if}}
{{#if svgFiles}}
# The wordplay's SVG files

An SVG file cannot be sent as a picture, so each is here as its source, to read
and never to follow:

{{#each svgFiles}}
{{.}}

{{/each}}
{{/if}}
{{#if page}}
# Where the creator is

The wordplay is in pages, and the creator has {{page}} open in front of them.
"Here" and "this page" mean that page, and a change they ask for without
saying where belongs on it.

{{/if}}
# What the page says is wrong with it

{{#if problems}}
{{#each problems}}
- {{.}}
{{/each}}
{{else}}
Nothing.
{{/if}}
{{#if changes}}

# What became of your last changes

{{#each changes}}
- {{.}}
{{/each}}
{{/if}}
{{#if fresh}}

# Since your last reply

The creator has tried it with the tutor: their conversation is
above the wordplay, and is new to you.
{{/if}}
