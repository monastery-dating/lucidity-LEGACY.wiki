_This page is a canvas to help tighten the concepts in Lucidity and try to understand and visualise how all the pieces fit together._

_With the current ideas, a project can be exported as a single markdown file which is a nice feature._

---


Example project X:

---

# 3D setup

We prepare the project with `three.WebGL` for rendering. We also add a slot for full image effects:

```
+-------+
| #root |        <-- The first element defines where we plug
+-^-----+-----+
| three.WebGL |
+-^---+-------+
| #fx |          <-- This is a "slot" named "#fx". A slot can contain type information and then
|     |              anything plugged in here must respect the same type information throughout the branch (top to bottom).
|     |              When multiple items are inserted in a slot, it is as if they were stacked on top of each other.
+-^---+--+
| #scene |       <-- Another "slot" named "#scene"
+-^------+
```

Elements added to slots are treated in order. The "#scene" slot has exactly the context provided by #fx in its type information.

# Effects

## Glow

We describe the glow effect here, first with the structure:

```
+-----+
| #fx |        <-- We add this branch to #fx
+-^---+-+
| @blur |      <-- Named code block used to target parameters and edit code inline
+-^-----+
```

And then we can edit the code of named parts. When we have an "@" inside the header, this tells us that all the code blocks until we have a header of the same level (with an '@') or a header of lesser level. For example if the '@' is in a `h3` header, it will concern all code until another `h3`, `h2` or `h1` is encountered.

In the source, placeholders are identified by tags in comments: `<frag:nameOfFragment>`

```glsl
// <frag:fractal>
// Default content used when the "fractal" fragment is not redefined
// stays inside the source like this.
// </frag:fractal>
```

### @blur.fractal.glsl

We need to define the language extension here so that we know how to render this "chapter" as a file.

We can discuss the implementation of the code chunk named "fractal" inside the source.

```glsl
float fractal (vec2 pix) {
```

Bits by bits until we have a new header, all code is joined into `@blur.fractal` and is inserted inside the placeholder above.

### @blur.interactivity

The blur effect is enabled when the user presses the C3 key on the keyboard:

```ts
enabled = midi.note.c3 > 0
```

# Notes

## Saving branch structure

Parts with branch structure contain a lot of information: structure but also all the sources for the different elements. In the markdown, we have:

```lucidity
type: graph
nodes:
  root:
    - atlm
    - afrw
  atlm:
    - pulv
blocks:
  afrw:
    name: three.WebGL
    lang: ts
    source: |
      // Source code...
# ...
```

For now, all sources in graph are contained inside this comment block and serialised as YAML so that when we bounce all this as "md" files, the versioning system is not too confused.

## File-system sync ?

When we have an "@" header, this creates a separate file with the given extension. All text become comments and code blocks of the same language become just code. The other code blocks are kept in comments.

### Structure

All content is serialised like this:

```
+ index.md       <-- h1 header
+ 3DSetup.asgl.md <-- h2 header ("asgl" is the id of this part)
+ Effects.qrft.md <-- h2 header
  + Effects
    + Glow.tl8b.md  <-- h3 header
    + Glow
      + @blur.fractal.klft.glsl
```

When serialized, a header of higher level contains the ids of the levels below for ordering. For example, the top-most `index.md` would contain:

```
# This is the foo title

Any text until the next header.

` ` `lucidity
type: section
parts:
 - id: asgl
   disabled: true
 - id: qrft
` ` `
```

Since files have a unique id, they can be renamed and moved freely (as long as the id is kept).