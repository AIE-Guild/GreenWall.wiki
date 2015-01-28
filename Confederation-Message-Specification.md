This document is a specification of the message syntax used by the GreenWall add-on.  This is intended for developers who wish to extend GreenWall, write their own client, or write another add-on which communicates directly with GreenWall.

The message format is given in a simplified summary overview, followed by a more explicit definition in [Augmented Backus-Naur Form][1] (ABNF).

## Version 1 Format ##

### Summary ###

> __*tag*__#__*opcode*__##__*content*__

### ABNF ###

```
message   = opcode "#" tag "#" reserved "#" content    ; must be no longer than 255 characters in length.

tag       = *( %x01-09 / %x0B-39 / %x3B-7B / %x7C-7E )
opcode    = "C" / "A" / "B" / "N" / "R" / "M"
reserved  = ""
content   = *( %x01-09 / %x0B-7B / %x7C-7E )
```

### Variables ###

<dl>
  <dt>message</dt>
  <dd>The entire message must be 255 characters or shorter.</dd>

  <dt>tag</dt>
  <dd>This is a short identifier (or nickname) for the co-guild which the sender is a member of.</dd>

  <dt>opcode</dt>
  <dd>A single character indicating the type of message.</dd>
  <dd>
    <dl>
      <dt>C</dt>
      <dd>Normal chat text.</dd>

      <dt>A</dt>
      <dd>Achievement text.</dd>

      <dt>B</dt>
      <dd>Broadcast text.  This is used for system messages (e.g. "Eggloas has gone offline.").</dd>

      <dt>N</dt>
      <dd>GreenWall client notice.  Not shown to the user.</dd>

      <dt>R</dt>
      <dd>GreenWall client request.  This initiates an action by other GreenWall clients.</dd>

      <dt>M</dt>
      <dd>Addon chat text.  Not currently implemented.</dd>
    </dl>
  </dd>

  <dt>reserved</dt>
  <dd>Reserved for future use.  This should be an empty string.</dd>

  <dt>content</dt>
  <dd>The content of the message.</dd>
</dl>

## Version 2 ##


[1]: http://en.wikipedia.org/wiki/Augmented_Backus%E2%80%93Naur_Form