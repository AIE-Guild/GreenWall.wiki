This document is a specification of the message syntax used by the GreenWall add-on.  This is intended for developers who wish to extend GreenWall, write their own client, or write another add-on which communicates directly with GreenWall.

The message format is specified in [Augmented Backus-Naur Form][1] (ABNF).

## Version 1 Transport Layer ##

### Syntax ###

```
message	    = opcode "#" guild-id "#" reserved "#" data

guild-id    = *( TAGCHAR )
opcode      = "C" / "A" / "B" / "N" / "R" / "M"
reserved    = ""
data        = *( CMCHAR )

TAGCHAR     = %x01-09 / %x0B-39 / %x3B-7B / %x7C-7E
CMCHAR      = %x01-09 / %x0B-7B / %x7C-7E
```

### Variables ###

- __message__ : The entire message must be 255 characters or shorter.

- __opcode__ : A single character indicating the type of message.
  - `C` : Normal chat text.
  - `A` : Achievement text.
  - `B` : Broadcast text.  This is used for system messages (e.g. "Eggloas has gone offline.").
  - `N` : GreenWall client notice.  Not shown to the user.
  - `R` : GreenWall client request.  This initiates an action by other GreenWall clients.
  - `M` : Addon chat text.  Not currently implemented.

- __guild-id__ : This is a short identifier (or tag) for the co-guild which the sender is a member of.</dd>

- __reserved__ : Reserved for future use.  This should be an empty string.

- __data__ : The content of the message, without extra encoding.

- __TAGCHAR__ : ASCII character accepted for chat messages by the [WoW API][2] and excluding the separator character ("#").

- __CMCHAR__ : ASCII character accepted for chat messages by the [WoW API][2].


## Version 2 Transport Layer ##

### Syntax ###

```
message     = *( segment ) termseg

segment     = version "#" conf-id "#" guild-id "#" flags "#" sequence "#" data
termseg     = version "#" conf-id "#" guild-id "#" termflags "#" sequence "#" data

version     = "2"
conf-id     = *( TAGCHAR )
guild-id    = *( TAGCHAR )
flags       = B32HLO
termflags   = B32HHI
sequence    = B32HLO / B32HHI
data        = *( B64BCA )

TAGCHAR     = %x01-09 / %x0B-39 / %x3B-7B / %x7C-7E
B32HLO      = %x30-39 / %x41-46
B32HHI      = %x47-56
B64BCA      = %x24 / %x2A / %x2D / %x30-39 / %x41-5A / %x5F / %x61-7A 
```
### Variables ###

- __message__, __segment__ : A single message may be sent in multiple segments, which prevents clipping of large strings in guild chat..

- __version__ : This is always set to "2".

- __conf-id__ : This is a short identifier (or tag) for the confederation to which a guild belongs.  This allows multiplexing of traffic for multiple confederations on a single channel.

- __guild-id__ : This is a short identifier (or tag) for the guild.  This may be used by the receiver for filtering purposes.

- __flags__, __termflags__ : A set of segment options represented as a 5-bit vector and encoded using [base32hex][3] encoding without padding.  The __flags__ vector has the high-order bit cleared and __termflags__ has the high-order bit set. 

- __sequence__ : A sequence number between 0 and 31, inclusive, representing the position of the segment within the message.  This field is encoded using [base32hex][3] encoding without padding.

- __data__ : The content of the message, encoded using [base64url][4] with a modified alphabet described in the next section.

- __TAGCHAR__ : ASCII character accepted for chat messages by the [WoW API][2] and excluding the separator character, `#`.

- __B32HLO__, __B32HHI__ : A 5-bit integer encoded using [base32hex][3] encoding without padding. __B32HLO__ vector has the high-order bit cleared and __B32HHI__ has the high-order bit set.

- __B64BCA__ : A character in the [base64url][4] alphabet with the following modifications: `S` is replaced with `$` and `s` is replaced with `*`. 

### Data Encoding ###



[1]: http://en.wikipedia.org/wiki/Augmented_Backus%E2%80%93Naur_Form
[2]: http://www.wowwiki.com/ValidChatMessageCharacters
[3]: http://tools.ietf.org/html/rfc4648#section-7
[4]: http://tools.ietf.org/html/rfc4648#section-5