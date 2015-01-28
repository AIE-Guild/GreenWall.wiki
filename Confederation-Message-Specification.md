This document is a specification of the message syntax used by the GreenWall add-on.  This is intended for developers who wish to extend GreenWall, write their own client, or write another add-on which communicates directly with GreenWall.

The message format is specified in [Augmented Backus-Naur Form][1] (ABNF).

## Version 1 Transport Layer ##

### Syntax ###

```
message	    = opcode "#" tag "#" reserved "#" data

tag         = *( CMCHAR )
opcode      = "C" / "A" / "B" / "N" / "R" / "M"
reserved    = ""
data        = *( CMCHAR )

CMCHAR      = %x01-09 / %x0B-7B / %x7C-7E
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

  <dt>CMCHAR</dt>
  <dd>Characters accepted for chat messages by the [WoW API][2].
</dl>

## Version 2 Transport Layer ##

### Syntax ###

```
message     = *( segment ) termseg

segment     = version "#" tag "#" e-flags "#" sequence "#" data
termseg     = version "#" tag "#" o-flags "#" sequence "#" data

tag         = *( %x01-09 / %x0B-39 / %x3B-7B / %x7C-7E )
version     = "2"
e-flags     = EB32HEX
o-flags     = OB32HEX
sequence    = EB32HEX / OB32HEX
data        = *( B64BCA )

EB32HEX     = "0" / "2" / "4" / "6" / "8" / "A" / "C" / "E" 
EB32HEX     =/ "G" / "I" / "K" / "M" / "O" / "Q" / "S" / "U"

OB32HEX     = "1" / "3" / "5" / "7" / "9" / "B" / "D" / "F"
OB32HEX     =/ "H" / "J" / "L" / "N" / "P" / "R" / "T" / "V"

B64BCA      = %x24 / %x2A / %x2D / %x30-39 / %x41-5A / %x5F / %x61-7A 
```


[1]: http://en.wikipedia.org/wiki/Augmented_Backus%E2%80%93Naur_Form
[2]: http://www.wowwiki.com/ValidChatMessageCharacters