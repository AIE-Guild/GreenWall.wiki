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

- __message__ : The entire message must be 255 characters or shorter.

- __tag__ : This is a short identifier (or nickname) for the co-guild which the sender is a member of.</dd>

- __opcode__ : A single character indicating the type of message.
  - `C` : Normal chat text.
  - `A` : Achievement text.
  - `B` : Broadcast text.  This is used for system messages (e.g. "Eggloas has gone offline.").
  - `N` : GreenWall client notice.  Not shown to the user.
  - `R` : GreenWall client request.  This initiates an action by other GreenWall clients.
  - `M` : Addon chat text.  Not currently implemented.

- __reserved__ : Reserved for future use.  This should be an empty string.

- __data__ : The content of the message, without extra encoding.

- __CMCHAR__ : ASCII character accepted for chat messages by the [WoW API][2].


## Version 2 Transport Layer ##

### Syntax ###

```
message     = *( segment ) termseg

segment     = version "#" c-tag "#" g-tag "#" flags "#" sequence "#" data
termseg     = version "#" c-tag "#" g-tag "#" termflags "#" sequence "#" data

version     = "2"
c-tag       = *( TAGCHAR )
g-tag       = *( TAGCHAR )
flags       = B32HEXLO
termflags   = B32HEXHI
sequence    = B32HEXLO / B32HEXHI
data        = *( B64BCA )

TAGCHAR     = *( %x01-09 / %x0B-39 / %x3B-7B / %x7C-7E )
B32HEXLO    = %x30-39 / %x41-46
B32HEXHI    = %x47-56
B64BCA      = %x24 / %x2A / %x2D / %x30-39 / %x41-5A / %x5F / %x61-7A 
```


[1]: http://en.wikipedia.org/wiki/Augmented_Backus%E2%80%93Naur_Form
[2]: http://www.wowwiki.com/ValidChatMessageCharacters