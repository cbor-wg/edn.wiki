The specification is short on background material such as
architectural considerations and requirements.
This is intentional, as the specification already is longer than
desirable.

This page is intended to capture some of this information, so it can
be referred to in the ongoing discussion.

## Objective of EDN (Diagnostic Notation) in General

The overall objective for EDN is captured well in the first two
paragraphs of [Section 8 of RFC 8949][8-1], which will not be repeated here.

[8-1]: https://www.rfc-editor.org/rfc/rfc8949#section-8-1

Three requirements follow directly:

* For each well-formed CBOR data item, EDN needs to have a way to
  represent it.
* As a diagnostic tool, EDN provides additional information (such as
  [encoding indicators][8.1]).
* EDN is intended both (1) for creation by humans ("keyboarding") and
  their consumption and (2) for creation and consumption by tools.
  Implementations may have specific support for both axes (e.g.,
  pretty-printing, annotations).

[8.1]: https://www.rfc-editor.org/rfc/rfc8949#section-8.1

## Architecture of EDN

The technical approach of EDN is summarized in [the following
paragraphs of Section 8 of RFC 8949][8-3], which see.

[8-3]: https://www.rfc-editor.org/rfc/rfc8949#section-8-3

Thus, EDN implicitly takes on board the architecture of JSON and extends it.

A number of architectural requirements stem from this relationship:

* Every interoperable JSON text [[I-JSON][]] needs to be a valid EDN
  item as well; EDN tools this implicitly can serve as a bridge between
  JSON and CBOR.
* Like JSON texts, EDN will be used in a variety of environments.

[I-JSON]: https://www.rfc-editor.org/rfc/rfc7493

However, there also is a big difference:
n
* JSON as a representation format is fixed and will not be extended.
  Conversely, CBOR was designed for extensibility and has two major extension
  points (tags, simple values).  This needs to be reasonably reflected in the
  CBOR-related languages as well.

## Extensibility in CBOR-related languages

CDDL has a major extension point, control operators, which provides a
strong axis of evolution (at the time of writing, there are 37 control
operators in the registry).

The purpose of the EDN-literal work is to provide an extension point,
application oriented literals, that works together with CBOR's
extension points (tags, simple values).

A major decision of the CBOR ecosystem was that extension points for
both the format and both languages are designed to be friendly to
**third-party extension**.

Each of these extension points is organized by an IANA registry, to
which anyone can contribute; experts for the registry cannot be
presumed to be the ultimate barrier against extensions with certain
bad properties (although they can be very instrumental in raising
their overall quality).

The significance of openness to third-party extensions leads to a
number of requirements:

* Isolation: Adding an extension MUST NOT destabilize the base
  standards or any other extension specification.

* Pluggable Implementability: Implementations must be able to allow
  adding implementations of an extension point without destabilizing
  themselves or other extensions.
  (This can realistically only be fully supported in a bazaar style of
  evolution.
  Obviously, implementations can also choose not to be extensible or
  to be very selective about extensions, enabling cathedral-style
  evolution.
  But the extension mechanism cannot be designed assuming or even
  favoring this.)

* Permissionless Innovation: Implementations should be able to enable
  the use of an extension even if not all libraries in use in a
  processing pipeline already fully implement it; usually that implies
  offering fallback solutions at the programming interfaces (compare
  [tag 999] in EDN).

[tag 999]: https://www.ietf.org/archive/id/draft-ietf-cbor-edn-literals-16.html#section-4.1

## Implementability in Development Environments and Operation

The two CBOR-related languages CDDL and EDN are often used during
development, as part of the source code or as revision controlled test
data.
Similar considerations apply to operational use (e.g., diagnostics and
debugging).
This means these languages MUST be accessible to code editors and
revision control systems in multi-platform development or operational
environments.
This is even more significant because the representation format itself
is binary.

* Specifically, it MUST be possible to use these languages in a
"printable ASCII + newlines" configuration (base repertoire, where
newlines are represented in one of the two variants remaining in wide
use, i.e., CRLF or LF).

This does not mean that the language must be limited to using ASCII
(which wouldn't work very well where EDN is describing general UTF-8
text strings).
It does mean:

* There needs to be a mode in which characters beyond the base
repertoire can be represented in the base repertoire ("escaping").

JSON shows that it can be very easy for a tool to convert instances
from a larger repertoire into just using the base repertoire.  Some of
this is achieved in JSON by radically restricting the representation
of text strings (no C0 characters at all).

* EDN needs to maintain this important property of seamless conversion
to the base repertoire, even in the presence of extensions that may
themselves make heavy use of more liberal repertoires.

* To enable meeting the requirements for bazaar-style evolution, EDN
*cannot* rely on each extension to provide seamless conversion
functionality for its literals; base repertoire support including
seamless conversion MUST be a feature of the base language.

## Building Extensions on Top of Existing Libraries

EDN application-oriented literals often employ industry-standard
formats for which implementations are widely available.

* An extension implementation should be able to use such libraries, as
opposed to requiring the creation of EDN-specific libraries or
variants of existing libraries.

An implementation that uses the specification's ABNF for the base
implementation may not want to use ABNF provided with an extension
specification, if any.
The same is true at the specification level; it is questionable
whether extension specifications (e.g., for [notating CRIs in
EDN][CRI-EDN]) should even provide their own ABNF-based restatements
of formats widely used by an existing ecosystem.

[CRI-EDN]: https://www.ietf.org/archive/id/draft-ietf-core-href-20.html#appendix-B
