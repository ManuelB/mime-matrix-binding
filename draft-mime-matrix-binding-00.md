```
Independent Submission                                    M. Blechschmidt
Internet-Draft                                             December 2026
Intended status: Informational
Expires: June 2027
```

# A Binding of MIME Messages to Matrix Room Events

`draft-mime-matrix-binding-00`

## Abstract

This document specifies how an Internet Message Format message with a MIME
body (an "email") is carried in a single Matrix room event. The binding
transports the original message octets unchanged, so that digital signatures
and application payloads survive, and adds a structured index of the message
that is a subset of the JMAP `Email` object. Matrix clients that do not
implement this document see an ordinary file message containing an `.eml`
file. A JMAP server can expose rooms that contain such events as mailboxes
without keeping state beyond what Matrix already stores.

The first profile defined on top of the binding targets the German
Telematikinfrastruktur: every message that can be sent with KIM
(Kommunikation im Medizinwesen) can be sent, without loss of content or of
the KIM service identifier (Dienstkennung), through a TI-Messenger (TI-M)
room.

## Status of This Memo

This is a working draft. It is not a product of the IETF, of the
Matrix.org Foundation, or of gematik, and it has no standing with any of
them. The identifiers in Section 3.3 are placeholders. Appendix C lists the
statements about KIM and TI-M that still have to be checked against the
normative gematik specifications.

## Table of Contents

1. Introduction
2. Conventions and Terminology
3. Overview
4. The MIME Binding Object
5. The Email Index
6. The Carrier Event
7. Relations Between Messages
8. Sending and Receiving
9. JMAP Compatibility
10. KIM Profile for TI-Messenger
11. Security Considerations
12. Privacy Considerations
13. IANA Considerations
14. References
- Appendix A. Examples
- Appendix B. Implementation Notes: Computing the Email Index
- Appendix C. Open Issues

---

## 1. Introduction

Email and Matrix solve overlapping problems with different data models. An
email is a self-contained octet string: header fields followed by a MIME
body tree [RFC5322] [RFC2045]. A Matrix event is a JSON object of at most
65 536 octets that lives in a room and may reference binary content stored
in a content repository [MATRIX-CS].

Many applications are defined in terms of email: they prescribe header
fields, MIME structures, attachment types, and S/MIME signatures. In German
healthcare, KIM carries more than thirty such applications (electronic
certificates of incapacity for work, discharge letters, laboratory orders,
and others), each identified by a Dienstkennung [KIM-DK]. The TI-Messenger
is a Matrix-based messenger for the same participants [TIM-BASIS]. Today a
document defined for KIM cannot be sent through TI-M in a way a receiving
system can process automatically.

This document closes that gap with a binding that has four goals:

1. **Fidelity.** The receiver can recover the exact octets of the message
   the sender had. Nothing is re-encoded, so signatures stay valid.
2. **Fallback.** A Matrix client that knows nothing about this document
   shows a readable text and offers the message as a downloadable file.
3. **JMAP alignment.** The structured part of the event uses the data
   model, property names, and data types of JMAP [RFC8620] [RFC8621]. A
   JMAP server can serve `Email/get` from the event alone for most
   properties.
4. **No new transport.** Only the Matrix Client-Server API as deployed is
   required: one event type that every client supports, plus the content
   repository.

Non-goals: this document does not define how email addresses are resolved to
Matrix users or rooms in general, does not define an SMTP gateway, and does
not replace Matrix-native messaging features with email ones.

## 2. Conventions and Terminology

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in BCP 14
[RFC2119] [RFC8174] when, and only when, they appear in all capitals, as
shown here.

JSON data types `Id`, `UnsignedInt`, `UTCDate`, and `Date` are used as
defined in Section 1 of [RFC8620]. `String|null` means the value is a string
or JSON `null`.

**Raw message**: The complete octet sequence of a message in Internet
Message Format [RFC5322], including header section and body, with CRLF line
endings.

**Carrier event**: The Matrix event that transports one raw message
according to this document.

**Binding object**: The JSON object in the carrier event's content that
holds everything this document defines (Section 4).

**Email index**: The subset of a JMAP `Email` object inside the binding
object that describes the raw message (Section 5).

**Blob**: An octet sequence stored in the Matrix content repository and
addressed by an `mxc://` URI.

**Binding-aware**: A client or gateway that implements this document.

**Gateway**: A binding-aware component that converts between another mail
transport (SMTP, JMAP, KIM) and carrier events.

## 3. Overview

### 3.1. Two Representations, One Authority

A carrier event holds the message twice:

```
+------------------------- carrier event -------------------------+
| type: m.room.message          msgtype: m.file                   |
|                                                                 |
| body / formatted_body   <- fallback text for unaware clients    |
| filename, info, file    <- fallback: the message as .eml file   |
|                                                                 |
| org.example.mime:       <- binding object                       |
|   raw:   [ blob, ... ]  <- AUTHORITATIVE: raw message octets    |
|   sha256, size                                                  |
|   email: { ... }        <- index: JMAP Email subset             |
|   detached: { ... }     <- optional decoded copies of parts     |
+-----------------------------------------------------------------+
```

The raw message is authoritative. The email index is a cache that lets a
client render a message list, a preview, and an attachment list without
downloading anything. Whenever index and raw message disagree, the raw
message wins (Section 8.2).

### 3.2. Why Not Map MIME Parts to Matrix Events

Mapping each body part to its own native event (`m.text`, `m.image`,
`m.file`) would look more natural in a Matrix client but cannot meet the
fidelity goal. Header fields, part order, boundaries, transfer encodings,
and nested `multipart/signed` or `application/pkcs7-mime` structures have no
Matrix equivalent, and a signature over a MIME entity is only verifiable
over the exact octets. An email is also atomic, while a group of events can
be partially delivered, redacted, or edited.

### 3.3. Identifiers

This document defines one content property for `m.room.message` events:

| Purpose        | Identifier in this draft |
|----------------|--------------------------|
| Binding object | `org.example.mime`       |

`org.example.mime` is a placeholder. Matrix reserves the `m.` prefix for
identifiers defined by the Matrix specification and asks everyone else to
use reverse domain notation under a domain they control [MATRIX-CS]. Before
any implementation is deployed, the placeholder MUST be replaced by an
identifier under the namespace of the organisation that publishes this
specification. Implementations MUST NOT ship with `org.example.mime`.

## 4. The MIME Binding Object

The binding object is the value of the `org.example.mime` property of the
carrier event's content. It has the following properties:

- **version**: `UnsignedInt` (REQUIRED)
  The version of this binding. This document defines version `1`. A
  receiver that finds a higher value MUST treat the event as an ordinary
  file message.

- **raw**: `Segment[]` (REQUIRED)
  One or more segments. The raw message is the concatenation of the
  segments' contents in array order. The array MUST NOT be empty.

- **size**: `UnsignedInt` (REQUIRED)
  The length of the raw message in octets. It MUST equal the sum of the
  segment sizes.

- **sha256**: `String` (REQUIRED)
  The SHA-256 digest of the raw message, encoded as unpadded base64
  [RFC4648], the encoding Matrix uses for hashes.

- **email**: `EmailIndex` (REQUIRED)
  The email index (Section 5).

- **unwrapped**: `String[]` (OPTIONAL, default: empty)
  The security layers the sender removed from the raw message to arrive at
  the entity the email index describes (Section 5.5).

- **detached**: `String[DetachedPart]` (OPTIONAL)
  A map from `partId` to a decoded copy of that body part (Section 4.2).

Receivers MUST ignore properties of the binding object they do not
understand.

### 4.1. Segments

A **Segment** has the following properties:

- **url**: `String` — an `mxc://` URI of an unencrypted blob, or
- **file**: `EncryptedFile` — an encrypted blob as defined for encrypted
  attachments in [MATRIX-CS].
  Exactly one of `url` and `file` MUST be present.
- **size**: `UnsignedInt` (REQUIRED) — the length of the segment's
  plaintext in octets.

In a room with encryption enabled, every segment MUST use `file`.

A raw message SHOULD be sent as a single segment. A sender MAY split the
raw message into several segments only when it is larger than the upload
limit announced by its homeserver (`m.upload.size`). Segment boundaries
carry no meaning; a sender MAY split at any octet.

The blob of a segment MUST contain the raw octets only. It MUST NOT be
compressed, re-encoded, or have its line endings changed.

### 4.2. Detached Parts

Reading one attachment from a large message would otherwise require
downloading and parsing the whole raw message. A sender MAY therefore
upload decoded copies of individual leaf body parts. A **DetachedPart** has
the following properties:

- **url** or **file**: as for segments; exactly one MUST be present.
- **size**: `UnsignedInt` (REQUIRED) — the length of the decoded content
  in octets. It MUST equal the `size` of the corresponding body part in the
  email index.
- **sha256**: `String` (REQUIRED) — the SHA-256 digest of the decoded
  content, as unpadded base64.

The content of a detached part is the body part's content after removing
its Content-Transfer-Encoding and nothing else. No charset conversion is
applied.

Detached parts are copies. They never replace octets in the raw message,
and a receiver that needs a verifiable result (for example to check a
signature) MUST use the raw message.

## 5. The Email Index

### 5.1. Relation to JMAP

The email index is a JSON object whose properties are properties of the
JMAP `Email` object with the same names, types, and semantics as in
Section 4.1 of [RFC8621]. The sender computes them from the raw message by
the algorithms given there, in particular those of Sections 4.1.2 (header
field parsing) and 4.1.4 (body parts).

Senders are not expected to implement these algorithms from scratch.
Appendix B reviews an existing open-source parser that produces JMAP `Email`
objects from raw messages and lists the steps needed to turn its output into
a conforming email index.

Properties that JMAP defines as specific to a server or account are not
part of the event. They are derived by whoever serves JMAP (Section 9).
These properties MUST NOT appear in the email index:

`id`, `blobId`, `threadId`, `mailboxIds`, `keywords`, `size`, `receivedAt`

and, within every `EmailBodyPart`: `blobId`.

### 5.2. Properties

The following properties are REQUIRED:

- **messageId**: `String[]|null`
- **from**: `EmailAddress[]|null`
- **to**: `EmailAddress[]|null`
- **subject**: `String|null`
- **sentAt**: `Date|null`
- **hasAttachment**: `Boolean`
- **preview**: `String` (at most 256 characters)
- **bodyStructure**: `EmailBodyPart`

The following properties are OPTIONAL. A sender SHOULD include each of them
when the corresponding header field is present or the list is not empty:

- **inReplyTo**, **references**: `String[]|null`
- **sender**, **cc**, **replyTo**: `EmailAddress[]|null`
- **textBody**, **htmlBody**, **attachments**: `EmailBodyPart[]`
- **bodyValues**: `String[EmailBodyValue]`
- **headers**: `EmailHeader[]`
- Any property of the form `header:{name}:{form}` or
  `header:{name}:{form}:all` as defined in Section 4.1.3 of [RFC8621]. This
  is how an application makes a specific header field available without
  including the complete `headers` list.

The property **bcc** MUST NOT be present (Section 8.1).

### 5.3. Body Parts

Each `EmailBodyPart` has the properties defined in Section 4.1.4 of
[RFC8621] except `blobId`: `partId`, `size`, `name`, `type`, `charset`,
`disposition`, `cid`, `language`, `location`, `subParts`, and optionally
`headers`.

This document adds two constraints:

1. `partId` MUST match `[A-Za-z0-9.]{1,32}` and MUST be unique within the
   message. RECOMMENDED values are IMAP-style section numbers: `1`, `2`,
   `2.1`. This is what widely deployed JMAP implementations emit, and the
   restricted alphabet makes it possible to derive a JMAP `blobId` for the
   part without a lookup table (Section 9.2).
2. As in JMAP, `partId` is `null` if and only if the part is of type
   `multipart/*`.

### 5.4. Size Budget

A Matrix event is limited to 65 536 octets including all fields added by
the homeserver, and encryption expands the content by about one third
[MATRIX-CS]. A sender therefore MUST keep the canonical JSON encoding of
the binding object within 30 000 octets. To do so it reduces the email
index in this order until the budget is met:

1. omit `headers` at the top level and in all body parts;
2. truncate `bodyValues` entries and set `isTruncated` to `true`, then omit
   `bodyValues`;
3. omit `detached`;
4. omit `textBody`, `htmlBody`, and `attachments` (they can be recomputed
   from `bodyStructure`);
5. replace the `subParts` of the deepest `multipart/*` parts by an empty
   array and add the property `org.example.mime.pruned` with value `true`
   to those parts.

The REQUIRED properties of Section 5.2 are never omitted. A message whose
REQUIRED properties alone exceed the budget MUST be sent with header values
truncated in the index; the raw message is unaffected.

### 5.5. Messages with Security Layers

When the raw message is protected with S/MIME [RFC8551], the useful
information is inside the protection. The sender chooses what the index
describes:

- **Detached signature (`multipart/signed`)**: The structure is visible.
  The index describes the raw message as is. `unwrapped` is absent.

- **Opaque signature (`application/pkcs7-mime; smime-type=signed-data`)**:
  A sender that can decode the CMS structure SHOULD index the signed
  content and set `unwrapped` to `["smime-signed"]`. If the signed content
  is itself a `message/rfc822` entity that represents the protected
  message (as in KIM, Section 10), the index describes that inner message.

- **Encryption (`enveloped-data`, `authenticated-enveloped-data`)**: A
  sender that cannot or will not decrypt indexes the raw message as is: a
  single part of type `application/pkcs7-mime`. A sender that decrypts
  SHOULD send the decrypted message as the raw message instead and rely on
  Matrix end-to-end encryption, because the original recipients' keys are
  in general not the room members' keys.

The elements of `unwrapped` are listed from the outermost layer inward.
This document defines the values `smime-signed` and `smime-encrypted`. The
value `smime-encrypted` is only meaningful when the room members hold the
decryption keys.

The index never asserts that a signature is valid. Signature status is
determined by the receiver (Section 11.2).

## 6. The Carrier Event

### 6.1. Event Type and Fallback Fields

The carrier event is of type `m.room.message`. Its content has the
following properties in addition to the binding object:

- **msgtype**: `m.file` if `raw` has exactly one segment; `m.text`
  otherwise.
- **body**: A plain-text rendering for clients that are not binding-aware.
  RECOMMENDED form: the subject, an empty line, and the beginning of the
  text body. It SHOULD NOT exceed 2 000 characters.
- **format**, **formatted_body**: OPTIONAL. If present, `format` MUST be
  `org.matrix.custom.html` and `formatted_body` MUST only use the HTML
  subset that Matrix permits in messages. A sender MUST NOT copy an HTML
  body part into `formatted_body` without sanitising it to that subset.

If `msgtype` is `m.file`:

- **filename**: A file name ending in `.eml`. RECOMMENDED: a name derived
  from the subject, or `message.eml`.
- **info**: An object with `mimetype` set to `message/rfc822` and `size`
  set to the binding object's `size`.
- **url** or **file**: Identical to the `url` or `file` of the single
  segment.

Because `filename` differs from `body`, clients that implement Matrix
v1.10 or later present `body` as a caption of the file [MATRIX-CS].

If `msgtype` is `m.text`, the body SHOULD end with a sentence that tells
the reader that the message is too large to be shown by this client.

A binding-aware client recognises a carrier event by the presence of the
binding object with a supported `version`, never by `msgtype` or
`info.mimetype`. It renders the message from the binding object and MUST
NOT additionally render the fallback fields.

### 6.2. Encryption

In a room with encryption enabled, the carrier event is encrypted like any
other message event, and all blobs MUST be encrypted attachments (`file`).
Since the binding object is part of the event content, the email index is
encrypted with the event. A sender MUST NOT place any part of the binding
object or of the message outside the encrypted content.

### 6.3. Immutability

An email is immutable. A carrier event MUST NOT be the target or the
source of an `m.replace` relation, and a receiver MUST ignore edits of
carrier events. A carrier event MAY be redacted; redaction removes the
binding object and thereby the references to the blobs, but does not by
itself delete the blobs from the content repository.

## 7. Relations Between Messages

Email expresses conversation structure through `Message-ID`, `In-Reply-To`,
and `References`; Matrix through `m.relates_to`. The header fields in the
raw message remain the authority for mail semantics. Matrix relations are
added so that Matrix clients display the conversation sensibly.

A binding-aware sender SHOULD keep a per-room map from `messageId` values
to event IDs of the carrier events it has seen. Then:

- If the message has an `In-Reply-To` whose first message ID maps to an
  event in the same room, the sender SHOULD set
  `m.relates_to.m.in_reply_to.event_id` to that event.
- A sender MAY additionally use a thread relation (`rel_type` `m.thread`)
  whose root is the event carrying the earliest message of `References`
  that is known in the room. It then follows the fallback rules for
  threads in [MATRIX-CS].
- A message that refers to another message by other means, such as a
  message disposition notification by `Original-Message-ID` [RFC8098],
  SHOULD be related to the event of the message it refers to with
  `m.in_reply_to`.

A receiver MUST NOT rely on these relations being present and MUST NOT
derive mail semantics from them.

Two carrier events in one room with the same `messageId` and the same
`sha256` are duplicates. A receiver SHOULD present only the earlier one.

A sender MAY set `m.mentions.user_ids` to the Matrix user IDs it knows to
correspond to the addresses in `to`.

## 8. Sending and Receiving

### 8.1. Sender Procedure

To send a raw message into a room, a binding-aware sender:

1. Removes all `Bcc` header fields from the raw message. This is the only
   modification this document permits. A sender that must reach blind
   recipients sends separate carrier events into rooms that the other
   recipients are not members of.
2. Verifies that the message is syntactically usable: a header section,
   CRLF line endings, lines no longer than 998 octets. A message that
   cannot be parsed far enough to compute the REQUIRED index properties
   MUST NOT be sent.
3. Computes `size` and `sha256` over the raw message.
4. Uploads the raw message to the content repository, encrypted if the
   room is encrypted, in one segment if the upload limit permits.
5. Computes the email index (Section 5) and, if desired, uploads detached
   parts.
6. Builds the carrier event (Section 6), adds relations (Section 7), and
   sends it.

A sender MUST NOT send a carrier event before all blobs it references have
been uploaded successfully.

If the room's homeserver or any policy applicable to the room does not
permit a blob of the required size, and segmentation does not help, the
sender MUST fail the submission and report the failure to the originator in
the way its submission interface provides (for a gateway accepting SMTP: a
permanent failure reply, or a delivery status notification [RFC3464]).

### 8.2. Receiver Procedure

A binding-aware receiver:

1. MAY render message lists and previews from the email index alone.
2. Before it presents the message body in full, exports the message,
   hands it to another application, or evaluates a signature, MUST
   download all segments, concatenate them, and verify `size` and `sha256`.
   On mismatch it MUST treat the message as corrupt and MUST NOT present
   content from the email index as the content of the message.
3. SHOULD recompute the security-relevant index properties (`from`,
   `sender`, `replyTo`, `to`, `cc`, `subject`, `sentAt`, and
   `bodyStructure`) from the verified raw message and use the recomputed
   values from then on. If recomputed values differ from the index in
   `from`, `sender`, or `subject`, it SHOULD warn the user.
4. When it uses a detached part, MUST verify that part's `sha256`.

### 8.3. Matrix Sender and Message Originator

The Matrix `sender` of the carrier event is authenticated by Matrix. The
`From` header field is a claim inside the message. They are different
things, and often legitimately so, for instance when a gateway sends on
behalf of many originators. A receiver MUST make the Matrix sender visible
alongside the `from` address and MUST NOT present `from` as verified merely
because the event arrived.

## 9. JMAP Compatibility

This section describes how a JMAP server (or a gateway acting as one) maps
rooms with carrier events onto the JMAP data model of [RFC8620] and
[RFC8621]. It places no requirements on Matrix clients.

### 9.1. Data Types

All values in the binding object conform to the JMAP data types of
Section 1 of [RFC8620]. Both JMAP and Matrix restrict integers to the range
that is exactly representable in IEEE 754 double precision, and Matrix
forbids non-integer numbers in events; this document defines none.

### 9.2. Derived Identifiers

JMAP `Id` values consist of 1 to 255 characters from `A-Za-z0-9_-`. The
following derivations are deterministic, so two JMAP servers for the same
account produce the same identifiers. They require a room version in which
event IDs use URL-safe base64 (room version 4 or later).

| JMAP value            | Derivation                                                 |
|-----------------------|------------------------------------------------------------|
| `Email.id`            | event ID without the leading `$`                           |
| `Email.blobId`        | `R` + `Email.id`                                           |
| `EmailBodyPart.blobId`| `P` + `Email.id` + `-` + `partId` with `.` replaced by `_` |
| `Email.threadId`      | `Email.id` of the thread root, or of the event itself      |
| `Mailbox.id`          | unpadded URL-safe base64 of SHA-256 of the room ID         |

Note: `.` is not permitted in a JMAP `Id`, hence the replacement; it is
reversible because `partId` cannot contain `_`. An `Email.id` may itself
contain `-`. An event ID without `$` is always 43 characters in the
supported room versions, so a part's `blobId` is parsed by position:
character 1 is `P`, characters 2 to 44 are the `Email.id`, character 45 is
`-`, and the remainder is the `partId` with `_` standing for `.`.

### 9.3. Derived Email Properties

| JMAP property | Source                                                           |
|---------------|------------------------------------------------------------------|
| `size`        | binding object `size`                                            |
| `receivedAt`  | `origin_server_ts` of the carrier event                          |
| `mailboxIds`  | the `Mailbox.id` of the room                                     |
| `keywords`    | account-specific; `$seen` MAY be derived from the user's read receipt; all others are stored by the JMAP server |
| all others    | the email index; if a requested property is absent from the index, the server computes it from the raw message |

### 9.4. Methods

- **Email/get, Email/query, Email/changes**: served from the room timeline.
  A redacted carrier event is a destroyed Email.
- **Blob download**: `Email.blobId` yields the raw message with media type
  `message/rfc822`. A part `blobId` yields the decoded part, taken from
  `detached` when present and otherwise extracted from the raw message.
- **Email/set (create) and Email/import**: the server constructs or takes
  the raw message. Creating an Email does not send anything; it MAY be
  kept in server-local storage until submission.
- **EmailSubmission/set**: sends the message as a carrier event following
  Section 8.1. Selecting the room from the envelope recipients is a matter
  of local policy. `undoStatus` is `final` once the event is sent.
- **Email/set (update)**: only `keywords` and `mailboxIds` can change in
  JMAP. Keyword changes are local. Moving a message between rooms is not
  supported; the server rejects such an update with `invalidProperties`.
- **Email/set (destroy)**: MAY be mapped to a redaction if the user has the
  power level to redact; otherwise the server hides the message for this
  account only.
- **Thread/get**: threads are computed from `messageId`, `inReplyTo`, and
  `references` as [RFC8621] describes, not from Matrix relations.

### 9.5. S/MIME Status

A JMAP server that implements [RFC9219] computes `smimeStatus` itself from
the raw message. It MUST NOT take signature status from the carrier event.

## 10. KIM Profile for TI-Messenger

This section defines additional rules for carrying KIM messages in TI-M
rooms. An implementation claims conformance to the "KIM profile" if it
follows Sections 4 to 8 and this section.

### 10.1. Background

A KIM client system hands an ordinary email (the "client mail") to a KIM
client module by SMTP. The client module signs the client mail with the
institution's key (C.HCI.OSIG of the SMC-B), encrypts the result for the
recipients, and sends an outer message whose body is
`application/pkcs7-mime; smime-type=authenticated-enveloped-data` and whose
subject is `KOM-LE-Nachricht`. The client mail travels inside as a
`message/rfc822` entity. Selected header fields, among them every field
whose name starts with `X-KIM-`, are copied to the outer message. The
receiving client module decrypts, verifies, and delivers the client mail to
the receiving client system, with the results recorded in header fields
[KIM-CM] [KIM-SMIME].

The application a message belongs to is named by the header field
`X-KIM-Dienstkennung`. Its value has three blocks separated by semicolons,
`Application;MessageType;Version`, for example `eAU;Lieferung;V1.2` or
`Arztbrief;VHitG-Versand;V1.2`. The value is case-sensitive and contains no
spaces. If the client system sets none, the client module sets
`KIM-Mail;Default;V1.0` [KIM-DK].

In TI-M, confidentiality between participants is provided by Matrix
end-to-end encryption, and participants are identified by Matrix user IDs
[TIM-BASIS]. KIM's encryption layer is addressed to KIM recipient
certificates and has no function inside a room.

### 10.2. What Is Carried

The raw message of a KIM profile carrier event is one of two forms:

- **Form C (client mail).** The client mail as the sending client system
  produced it, or as the receiving client module delivered it. This is the
  form every KIM-capable primary system already produces and consumes.
  `unwrapped` is absent.

- **Form S (signed client mail).** A message whose body is the CMS
  `signed-data` entity that the sending client module produced, that is,
  the outer KIM message after removal of the encryption layer only. Its
  header section is the header section of the outer KIM message with the
  `Content-Type` parameters changed to `smime-type=signed-data`. The email
  index describes the inner client mail, and `unwrapped` is
  `["smime-signed"]`. This form preserves the institution's signature so
  that every room member can verify it.

A gateway from KIM to TI-M SHOULD use form S when it has access to the
signed entity, and form C otherwise. A native TI-M sender without access
to an SMC-B signature uses form C.

The encrypted outer KIM message MUST NOT be used as the raw message.

### 10.3. Requirements

1. **Encryption.** A KIM profile carrier event MUST only be sent into a
   room with encryption enabled. All blobs MUST be encrypted attachments.

2. **Dienstkennung.** The raw message MUST contain exactly one
   `X-KIM-Dienstkennung` header field (in form S: the inner client mail and
   the outer header section both carry it, with equal values). A sender
   that originates a message without one MUST add
   `KIM-Mail;Default;V1.0` before computing `sha256`. The email index MUST
   contain the property `header:X-KIM-Dienstkennung:asText` with the exact
   value. Receivers route messages to application handlers by this
   property and MUST compare it octet for octet.

3. **Header preservation.** All header fields whose names start with
   `X-KIM-` or `X-KOM-LE-` MUST be preserved in the raw message. The email
   index SHOULD expose those present through `header:{name}:asText`
   properties, in particular the decryption and integrity check results
   set by a receiving client module when the message entered through a
   gateway.

4. **Size.** A KIM client mail may be up to 15 MiB without use of the KIM
   attachment service, and larger with it [KIM-CM]. A TI-M deployment that
   claims KIM parity MUST accept carrier events for every size KIM accepts.
   Senders use segmentation (Section 4.1) when the homeserver's upload
   limit is below the message size. Attachments that a KIM client module
   has moved to the attachment service MUST be re-inserted before the
   message is converted; a carrier event MUST NOT contain references to
   the KIM attachment service in place of content.

5. **Receipts.** KIM applications acknowledge messages with message
   disposition notifications [RFC8098], identified by Dienstkennungen of
   the form `Application;Eingangsbestaetigung;Version`. Such notifications
   are MIME messages and are carried as carrier events like any other.
   Matrix read receipts and delivery status MUST NOT be treated as a
   substitute for an application-level receipt.

6. **Application conformance.** The content of the raw message (MIME
   structure, attachment names and types, signed documents) is governed by
   the specification of the application named in the Dienstkennung, and is
   not changed by this profile. A message that is valid for an application
   when sent by KIM is valid for it when carried in TI-M.

### 10.4. Addressing

KIM addresses messages to email addresses; TI-M to rooms. This profile
does not change the address header fields of the client mail: `From`, `To`,
and `Cc` keep their KIM addresses, so that a message can cross between both
transports and replies remain routable.

Resolving a KIM address to a Matrix user ID is done through the directory
service of the Telematikinfrastruktur (VZD-FHIR), where the endpoints of an
organisation or practitioner are attached to the same directory entry. A
sender SHOULD send a carrier event into a room whose joined and invited
members are exactly the Matrix users resolved from the `From`, `To`, and
`Cc` addresses, and SHOULD create such a room if none exists. How rooms are
selected for functional mailboxes and automated systems is out of scope.

### 10.5. Gateways

A gateway from TI-M to KIM takes the raw message, converts form S to form C
by extracting the signed content, and submits the client mail to a KIM
client module, which signs and encrypts it anew. The gateway is then the
KIM sender in the cryptographic sense; the original signature of a form S
message is not conveyed. A gateway MUST NOT forward a message whose `From`
address it is not authorised to send for.

A gateway from KIM to TI-M MUST NOT alter the client mail other than as
Section 8.1 permits. It SHOULD NOT forward messages for which the receiving
client module reported a failed decryption or integrity check; if it does,
the result header fields MUST be preserved and exposed in the index.

## 11. Security Considerations

### 11.1. Index and Raw Message May Disagree

The email index is written by the sender and is not covered by any
signature in the message. A malicious sender can show one sender, subject,
or attachment list in the index and deliver another message in the raw
octets. Section 8.2 therefore requires verification before the message is
relied upon and recommends recomputation. Automated receivers, such as a
practice management system importing a document, MUST work from the
verified raw message only. The single exception is routing by Dienstkennung
(Section 10.3), after which the handler MUST confirm the value in the raw
message.

### 11.2. Signature Status

Nothing in a carrier event asserts that a signature is valid. `unwrapped`
describes structure only. Header fields such as integrity check results
were written by whoever produced the raw message and are exactly as
trustworthy as the Matrix sender of the event. A receiver that needs
assurance about the originator verifies the S/MIME signature itself
[RFC8551] against the trust anchors of its environment.

### 11.3. Spoofing

Matrix authenticates the event sender, not the `From` header field
(Section 8.3). User interfaces that show only the `from` address invite
impersonation. Where a directory relates email addresses and Matrix user
IDs, a receiver SHOULD indicate whether the Matrix sender is the directory
entry of the `from` address, a known gateway, or neither.

### 11.4. Active Content

Raw messages can contain HTML, scripts, remote resources, and executable
attachments. A binding-aware client applies the same precautions as a mail
user agent: HTML bodies are sanitised, remote content is not loaded without
consent, and `cid:` references are resolved only within the message. The
fallback `formatted_body` is restricted to Matrix's HTML subset
(Section 6.1).

### 11.5. Resource Exhaustion

`size` values are claims until verified. A receiver SHOULD refuse to
download messages above a local limit, SHOULD stop a download that exceeds
the announced segment size, and SHOULD limit MIME nesting depth and part
count when parsing.

### 11.6. Confidentiality of Blobs

Unencrypted blobs are readable by the homeservers involved and by anyone
who learns the `mxc://` URI, depending on the server's media
authentication. Encrypted attachments protect content but not size and
timing. Deleting or redacting a carrier event does not guarantee deletion
of its blobs.

### 11.7. Loss of Protection at Gateways

A gateway that decrypts a message and sends it into a room replaces one
protection with another. If the room is not encrypted, the message is
exposed to the homeservers. Section 10.3 forbids this for the KIM profile;
other deployments SHOULD apply the same rule to any message that arrived
encrypted.

## 12. Privacy Considerations

In an unencrypted room, the email index reveals addresses, subject, and
attachment names to the homeservers. Even in an encrypted room, homeservers
observe which users exchange messages, when, and the approximate size.

`Bcc` recipients are removed from the raw message (Section 8.1). Header
fields such as `Received` and `User-Agent` reveal infrastructure details of
the originator and are carried unchanged, as fidelity requires. A gateway
that is permitted to modify messages before they enter this binding MAY
remove them at that point.

The mapping from message IDs to event IDs (Section 7) is kept locally and
MUST NOT be published in room state.

## 13. IANA Considerations

This document has no IANA actions. The Matrix identifier it uses is
discussed in Section 3.3.

## 14. References

### 14.1. Normative References

- **[RFC2045]** Freed, N. and N. Borenstein, "Multipurpose Internet Mail
  Extensions (MIME) Part One: Format of Internet Message Bodies", RFC 2045,
  November 1996.
- **[RFC2119]** Bradner, S., "Key words for use in RFCs to Indicate
  Requirement Levels", BCP 14, RFC 2119, March 1997.
- **[RFC4648]** Josefsson, S., "The Base16, Base32, and Base64 Data
  Encodings", RFC 4648, October 2006.
- **[RFC5322]** Resnick, P., Ed., "Internet Message Format", RFC 5322,
  October 2008.
- **[RFC8174]** Leiba, B., "Ambiguity of Uppercase vs Lowercase in RFC 2119
  Key Words", BCP 14, RFC 8174, May 2017.
- **[RFC8551]** Schaad, J., Ramsdell, B., and S. Turner, "Secure/
  Multipurpose Internet Mail Extensions (S/MIME) Version 4.0 Message
  Specification", RFC 8551, April 2019.
- **[RFC8620]** Jenkins, N. and C. Newman, "The JSON Meta Application
  Protocol (JMAP)", RFC 8620, July 2019.
  <https://jmap.io/spec/rfc8620/>
- **[RFC8621]** Jenkins, N. and C. Newman, "The JSON Meta Application
  Protocol (JMAP) for Mail", RFC 8621, August 2019.
- **[MATRIX-CS]** The Matrix.org Foundation C.I.C., "Matrix Specification:
  Client-Server API", version 1.11 or later.
  <https://spec.matrix.org/latest/client-server-api/>

### 14.2. Informative References

- **[RFC3464]** Moore, K. and G. Vaudreuil, "An Extensible Message Format
  for Delivery Status Notifications", RFC 3464, January 2003.
- **[RFC8098]** Hansen, T., Ed. and A. Melnikov, Ed., "Message Disposition
  Notification", STD 85, RFC 8098, February 2017.
- **[RFC9219]** Melnikov, A., "S/MIME Signature Verification Extension to
  the JSON Meta Application Protocol (JMAP)", RFC 9219, April 2022.
- **[KIM-DK]** gematik GmbH, "Fachverfahren und Dienstkennungen KIM",
  as of 18 June 2026.
  <https://fachportal.gematik.de/test-und-serviceprodukte/fachverfahren-und-dienstkennungen-kim>
- **[KIM-CM]** gematik GmbH, "Spezifikation KOM-LE-Clientmodul"
  (gemSpec_CM_KOMLE), version 1.24.0, 15 October 2026.
  <https://gemspec.gematik.de/docs/gemSpec/gemSpec_CM_KOMLE/latest/>
- **[KIM-SMIME]** gematik GmbH, "KOM-LE S/MIME-Profil" (gemSMIME_KOMLE),
  version 1.9.0, 15 October 2026.
  <https://gemspec.gematik.de/docs/gemSMIME/gemSMIME_KOMLE/latest/>
- **[TIM-BASIS]** gematik GmbH, "Spezifikation TI-Messenger Basis"
  (gemSpec_TI-M_Basis), version 1.3.0, September 2026.
  <https://gemspec.gematik.de/docs/gemSpec/gemSpec_TI-M_Basis/latest/>
- **[MIME-TO-JMAP]** Gentle, J., "mime-to-jmap: Tools to convert RFC2822
  email messages to JMAP", version 0.2.0, June 2020.
  <https://github.com/josephg/mime-to-jmap>
- **[CYRUS]** The Cyrus IMAP project, "Cyrus IMAP server".
  <https://github.com/cyrusimap/cyrus-imapd>

---

## Appendix A. Examples

All examples are illustrative. Identifiers, keys, hashes, and addresses are
invented, and long values are shortened with `...`.

### A.1. A Simple Message in an Encrypted Room

Raw message (412 octets, shown with CRLF line endings omitted):

```
From: Alice Example <alice@example.org>
To: Bob Example <bob@example.net>
Subject: Meeting notes
Date: Fri, 04 Dec 2026 10:15:00 +0100
Message-ID: <7f3a.1@example.org>
MIME-Version: 1.0
Content-Type: text/plain; charset=utf-8

Hello Bob,

the notes from today's meeting are below.
...
```

Content of the carrier event, before encryption of the event:

```json
{
  "msgtype": "m.file",
  "body": "Meeting notes\n\nHello Bob,\n\nthe notes from today's meeting are below. ...",
  "filename": "Meeting notes.eml",
  "info": { "mimetype": "message/rfc822", "size": 412 },
  "file": {
    "v": "v2",
    "url": "mxc://example.org/AbCdEfGhIjKl",
    "key": {
      "kty": "oct", "alg": "A256CTR", "ext": true,
      "key_ops": ["encrypt", "decrypt"],
      "k": "aWF6-32KGYaC3A_FEUCk1Bt0JA37zP0wrStgmdCaW-0"
    },
    "iv": "w+sE15fzSc0AAAAAAAAAAA",
    "hashes": { "sha256": "fdSLu/YkRx3Wyh3KQabP3rd6+SFiKg5lsJZQHtkSAYA" }
  },
  "org.example.mime": {
    "version": 1,
    "raw": [
      {
        "file": { "v": "v2", "url": "mxc://example.org/AbCdEfGhIjKl", "...": "..." },
        "size": 412
      }
    ],
    "size": 412,
    "sha256": "n4bQgYhMfWWaL+qgxVrQFaO/TxsrC4Is0V1sFbDwCgg",
    "email": {
      "messageId": ["7f3a.1@example.org"],
      "from": [{ "name": "Alice Example", "email": "alice@example.org" }],
      "to": [{ "name": "Bob Example", "email": "bob@example.net" }],
      "subject": "Meeting notes",
      "sentAt": "2026-12-04T10:15:00+01:00",
      "hasAttachment": false,
      "preview": "Hello Bob, the notes from today's meeting are below. ...",
      "bodyStructure": {
        "partId": "1", "type": "text/plain", "charset": "utf-8",
        "size": 156, "name": null, "disposition": null, "cid": null,
        "language": null, "location": null
      },
      "textBody": [{ "partId": "1", "type": "text/plain", "size": 156 }],
      "bodyValues": {
        "1": {
          "value": "Hello Bob,\r\n\r\nthe notes from today's meeting are below.\r\n...",
          "isEncodingProblem": false,
          "isTruncated": false
        }
      }
    }
  }
}
```

### A.2. A KIM Message with Dienstkennung and Attachment (Form C)

The client mail is a `multipart/mixed` message with a text part and a PDF.
The attachment layout shown here is not the normative layout of the named
application.

```json
{
  "msgtype": "m.file",
  "body": "Arztbrief\n\nSehr geehrte Kolleginnen und Kollegen, anbei der Arztbrief ...",
  "filename": "Arztbrief.eml",
  "info": { "mimetype": "message/rfc822", "size": 1873310 },
  "file": { "v": "v2", "url": "mxc://tim.example/QrStUvWxYz", "...": "..." },
  "org.example.mime": {
    "version": 1,
    "raw": [
      {
        "file": { "v": "v2", "url": "mxc://tim.example/QrStUvWxYz", "...": "..." },
        "size": 1873310
      }
    ],
    "size": 1873310,
    "sha256": "3q2+7wAAAAB3q2+7wAAAAB3q2+7wAAAAB3q2+7wAAAA",
    "email": {
      "messageId": ["5c1e9@praxis.kim.example"],
      "from": [{ "name": "Praxis Dr. Muster", "email": "praxis-muster@kim.example" }],
      "to": [{ "name": "Klinikum Beispiel", "email": "aufnahme@klinikum.kim.example" }],
      "subject": "Arztbrief",
      "sentAt": "2026-12-04T09:02:11+01:00",
      "hasAttachment": true,
      "preview": "Sehr geehrte Kolleginnen und Kollegen, anbei der Arztbrief ...",
      "header:X-KIM-Dienstkennung:asText": "Arztbrief;VHitG-Versand;V1.2",
      "bodyStructure": {
        "partId": null, "type": "multipart/mixed", "size": 0,
        "subParts": [
          { "partId": "1", "type": "text/plain", "charset": "utf-8", "size": 214 },
          {
            "partId": "2", "type": "application/pdf", "size": 1368402,
            "name": "Arztbrief.pdf", "disposition": "attachment"
          }
        ]
      },
      "attachments": [
        {
          "partId": "2", "type": "application/pdf", "size": 1368402,
          "name": "Arztbrief.pdf", "disposition": "attachment"
        }
      ]
    },
    "detached": {
      "2": {
        "file": { "v": "v2", "url": "mxc://tim.example/MnOpQrSt", "...": "..." },
        "size": 1368402,
        "sha256": "u7vN3q2+AAAAu7vN3q2+AAAAu7vN3q2+AAAAu7vN3q0"
      }
    }
  }
}
```

### A.3. A Reply

The reply to the message of A.1 carries `In-Reply-To: <7f3a.1@example.org>`
in the raw message. The sender knows the event of the original message and
adds to the event content:

```json
{
  "m.relates_to": {
    "m.in_reply_to": { "event_id": "$Rqnc-F-dvnEYJTyHq_iKxU2bZ1CI92-kuZq3a5lr5Zg" }
  }
}
```

### A.4. JMAP View of A.1

A JMAP server answering `Email/get` for the event
`$Wm9vbS1ldmVudC1pZC1mb3ItZXhhbXBsZS1BMS0wMDAwMDA` returns, among others:

```json
{
  "id": "Wm9vbS1ldmVudC1pZC1mb3ItZXhhbXBsZS1BMS0wMDAwMDA",
  "blobId": "RWm9vbS1ldmVudC1pZC1mb3ItZXhhbXBsZS1BMS0wMDAwMDA",
  "threadId": "Wm9vbS1ldmVudC1pZC1mb3ItZXhhbXBsZS1BMS0wMDAwMDA",
  "mailboxIds": { "Pq7mV0c2xvZ0hBc2hPZlRoZVJvb21JZEV4YW1wbGUwMDA": true },
  "size": 412,
  "receivedAt": "2026-12-04T09:15:02Z",
  "subject": "Meeting notes",
  "bodyStructure": {
    "partId": "1",
    "blobId": "PWm9vbS1ldmVudC1pZC1mb3ItZXhhbXBsZS1BMS0wMDAwMDA-1",
    "type": "text/plain", "charset": "utf-8", "size": 156
  }
}
```

## Appendix B. Implementation Notes: Computing the Email Index

This appendix is informative.

### B.1. mime-to-jmap

[MIME-TO-JMAP] is a JavaScript/TypeScript library that converts a raw
message into a JMAP `Email` object. Its parser is the JMAP mail code of the
Cyrus IMAP server [CYRUS], extracted and compiled to WebAssembly; a thin
TypeScript wrapper exposes one function, `envelope_to_jmap(bytes, options)`,
which returns the `Email` JSON and, on request, the decoded attachments.
Because Cyrus is one of the reference server implementations of [RFC8621],
the output follows the algorithms that Section 5.1 of this document refers
to, including the selection of `textBody`, `htmlBody`, and `attachments`,
generation of `preview`, decoding of encoded words, and legacy character
sets (ICU is bundled).

The library was reviewed for this document at version 0.2.0 (npm, June
2020; last repository commit February 2021) by reading the wrapper source
and by running it under Node.js 22 against a `multipart/mixed` test message
with a nested `multipart/alternative`, a base64 attachment, an encoded-word
subject, and an `X-KIM-Dienstkennung` header field.

### B.2. What Works

- The output contains every property Section 5.2 requires, plus `headers`,
  `bodyValues`, `textBody`, `htmlBody`, and `attachments`.
- Header order is preserved in `headers`, and raw values are returned
  unmodified.
- `header:{name}:{form}` properties are supported through the `want_headers`
  option. `header:X-KIM-Dienstkennung:asText` returned the exact value
  required by Section 10.3.
- `partId` values are IMAP-style section numbers (`1.1`, `1.2`, `2`) and
  conform to Section 5.3 without conversion.
- With `with_attachments: true`, the decoded content of each entry of
  `attachments` is returned and can be uploaded as a detached part
  (Section 4.2).
- A 20 MiB message was parsed in well under a second. Larger sizes were not
  tested.
- The parser runs inside the WebAssembly sandbox, which contains
  memory-safety faults of the C code.

### B.3. Required Post-Processing

The output is a server-side `Email` object, not an email index. A sender
that uses the library MUST still do the following:

1. Remove `Bcc` header fields from the raw message *before* parsing
   (Section 8.1). The library reports `bcc` and lists the field in
   `headers` if it is present.
2. Delete the properties that Section 5.1 excludes: `id`, `blobId`, `size`,
   and `receivedAt` at the top level, and `blobId` in every body part,
   including the copies under `textBody`, `htmlBody`, and `attachments`.
   The library's blob identifiers (`G` followed by a SHA-1 digest) are
   Cyrus-specific and have no meaning to a receiver.
3. Delete `isDeleted` from every body part. It is a Cyrus extension, not a
   property of [RFC8621].
4. Apply the size budget of Section 5.4. The library always returns the
   complete `headers` list, per-part `headers`, and untruncated
   `bodyValues`, which together exceed the budget for most real messages.
5. Compute `size` and `sha256` of the binding object (Section 4) from the
   raw message itself; the library provides neither in usable form.
6. For an opaque-signed message (Section 5.5, form S of Section 10.2),
   decode the CMS structure first and run the parser on the signed
   content. The library treats `application/pkcs7-mime` as an opaque
   attachment.

### B.4. Defects and Risks

- **Does not load on current Node.js.** Under Node.js 22 the module fails
  with "Failed to parse URL" for `cyrus.wasm`, because the bundled
  Emscripten loader uses the global `fetch` when one exists. This is the
  repository's only open issue, reported in October 2025 and unanswered.
  Removing `globalThis.fetch` before the module is first required makes it
  load; this is a workaround, not a fix.
- **String input corrupts memory.** Passing the message as a JavaScript
  string instead of bytes fails with "memory access out of bounds": the
  wrapper offsets the allocated pointer by one and then writes and frees
  through it. Since a raw message is an octet string and may contain 8-bit
  data, callers have to pass a `Uint8Array` or `Buffer` in any case.
- **Unmaintained.** There has been no commit since February 2021. The
  embedded Cyrus code is a snapshot from 2019 or 2020 and has received
  none of the upstream fixes since.
- **Documentation and code disagree.** The README names the option
  `attachments` and the result field `arguments`; the code uses
  `with_attachments` and `attachments`.
- **Only attachments can be extracted.** Decoded content is returned for
  the parts listed in `attachments`. Inline parts that are not in that
  list are available only as `bodyValues` text.
- **Synchronous and not re-entrant.** A call blocks until the message is
  parsed, the whole message is copied into the WebAssembly heap, and the
  native side uses static buffers. One module instance processes one
  message at a time.
- **Bundle size.** The WebAssembly file is about 1.5 MB uncompressed,
  mostly character set tables.
- **Licensing is not uniform.** `package.json` declares MIT, the README
  carries an ISC-style permission notice for the wrapper, and the Cyrus
  code is under the Carnegie Mellon University licence, which requires an
  acknowledgement in redistributions. The bundled JSON library (Jansson)
  is MIT-licensed. A product that ships the library has to reproduce the
  CMU notice.

### B.5. Assessment

The library is a good fit for what Section 5 needs: it is the shortest
path from raw octets to an RFC 8621-conformant `Email` object, and its
output matched the expectations of this document in every property that
was checked. It is suitable as it stands for prototypes, conformance test
vectors, and as an oracle to compare another implementation against.

It is not suitable as an unmodified dependency of a production sender,
because it does not load on current Node.js without a workaround, is not
maintained, and embeds parser code that is several years behind its
upstream. For production use, the options are to fork it and rebuild from
a current Cyrus release, or to use a maintained JMAP mail implementation
and validate its output against this library.

In either case the library computes only the email index. Since the raw
message remains authoritative (Section 3.1) and receivers recompute
security-relevant properties (Section 8.2), a defect in the index parser
of a sender degrades previews but cannot change what a conforming receiver
finally presents or processes.

## Appendix C. Open Issues

The following points are unresolved or rest on sources that could not be
read in full while drafting. They need to be settled before this document
is used as a basis for implementation.

1. **Identifier namespace (Section 3.3).** `org.example.mime` is a
   placeholder. If the work is taken to gematik, an identifier under
   `de.gematik.tim.` would follow existing practice; that is gematik's
   decision.

2. **KIM header fields (Sections 10.1, 10.3).** Only `X-KIM-Dienstkennung`
   and the copying of `X-KIM-*` fields to the outer message were confirmed
   in the specification text. The exact names and value syntax of the
   decryption and integrity result fields (believed to be
   `X-KIM-DecryptionResult` and `X-KIM-IntegrityCheckResult`), of
   `X-KOM-LE-Version`, and of any further fields need to be taken from
   gemSpec_CM_KOMLE Sections 3.4 and 3.6.

3. **KIM S/MIME structure (Sections 10.1, 10.2).** The description of the
   outer message (content type, subject, opaque signature with C.HCI.OSIG,
   inner `message/rfc822`) follows a summary of gemSMIME_KOMLE and was not
   checked requirement by requirement. Form S depends on these details,
   and on whether a receiving client module makes the signed entity
   available to anything outside itself. If it does not, form S is only
   available to gateways integrated with a client module.

4. **KIM maximum size with attachment service (Section 10.3, item 4).**
   The 15 MiB limit without the attachment service is confirmed. The upper
   limit with it, and the limits TI-M homeservers apply to uploads, were
   not found. Without both numbers the parity requirement cannot be
   stated as a concrete minimum for `m.upload.size`.

5. **TI-M constraints (Section 10).** Not confirmed from the TI-M
   specifications: whether end-to-end encryption is mandatory in all
   rooms, which Matrix version is the baseline (1.11 and 1.17 are both
   cited), whether additional content properties in `m.room.message` are
   permitted or filtered, and media retention periods. If TI-M mandates
   deletion of media after a period shorter than the retention a KIM
   application expects, the profile needs a rule for it.

6. **Directory mapping (Section 10.4).** That KIM and TI-M endpoints of
   one participant are linked in VZD-FHIR through a common entry is
   assumed, not confirmed. The lookup procedure needs to be specified
   against the directory's FHIR profiles.

7. **Segmented fallback (Section 6.1).** With more than one segment,
   clients that are not binding-aware cannot obtain the message at all.
   An alternative is to forbid segmentation and require deployments to
   raise their upload limit.

8. **Room model for mail (Section 10.4).** One room per set of
   correspondents is the simplest rule but produces many rooms for
   systems that exchange mail with many partners. A dedicated room type
   for mail-like exchange may be preferable and would also give receivers
   a place to announce which Dienstkennungen they accept.

9. **Index parser (Appendix B).** The reviewed library is unmaintained.
   Whether to fork it, to depend on another implementation, or to publish
   test vectors that pin down the expected index for a set of sample
   messages is undecided. Test vectors would be useful independently of
   that choice, since senders using different parsers should produce
   equal indexes for equal messages.

10. **Native composition.** A Matrix client that composes a message
   natively must generate a raw message. Guidance for minimal, canonical
   generation (comparable to `Email/set` in JMAP) is not yet included.
