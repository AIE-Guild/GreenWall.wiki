This document is a specification of the message syntax used by the GreenWall add-on.  This is intended for developers who wish to extend GreenWall, write their own client, or write another add-on which communicates directly with GreenWall.

The message format is given in a simplified summary overview, followed by a more explicit definition in [Augmented Backus-Naur Form][1] (ABNF).

## Version 1 ##

### Summary ###

> _tag_#_opcode_##_content_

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
  <dt>tag</dt>
  <dd>This is a short identifier (or nickname) for the co-guild which the sender is a member of.</dd>

  <dt>opcode</dt>
  <dd>A single character indicating the type of message.</dd>

  <dt>content</dt>
  <dd>The content of the message.</dd>
</dl>

## Version 2 ##


[1]: http://en.wikipedia.org/wiki/Augmented_Backus%E2%80%93Naur_Form