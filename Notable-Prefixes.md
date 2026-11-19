Until the IANA registry is set up,
and (after that) to keep track of upcoming registrations, some possible things are listed here.

# Prefixes in the document

* mandatory-to-implement pre-existing ones: h, b64
* mandatory-to-implement: t1, b1, dt, ip
* not actually prefixes but reserved: false, true, null, undefined, pragma
* unused but reserved: b32, h32,
* optional to implement: hash, float

# Mailing list discussion

TDB: Summarize from [on-list](https://mailarchive.ietf.org/arch/browse/cbor/) discussions any that did not make it into the document (there was talk of raw'', and nan'', at least)

# Existing documents

* [I-D.bormann-core-cri-diagnostic-notation](https://datatracker.ietf.org/doc/draft-bormann-core-cri-diagnostic-notation/) for `cri'http://example.com'`
* [I-D.ietf-cbor-edn-e-ref](https://datatracker.ietf.org/doc/draft-ietf-cbor-edn-e-ref/) for e'' and ref''
* [I-D.bormann-cbor-edn-mapkey](https://datatracker.ietf.org/doc/draft-bormann-cbor-edn-mapkey/) mapkey<<>>

# Christian's list of planned prefixes for existing tags

Urgent ("I want to send the tags and have the client see it, soon"):

* UUID'0000-11-2222-99' (or whatever the precise format is) for 37(h'000011222299')
* B64U'', B64'', H'' and HLOW'' for tags 21, 22, 23 and 108, respectively (B64 and H might need a suffix if the "reserved" state is in the way)
* MAC'00:11:22:33:44:55' for 48(h'001122334455')

Would also like to have:

* `DTEXT'1996-12-19T16:39:57-08:00[America//Los_Angeles][u-ca=hebrew]'` for 1001, analogous to DT''
* DECFRAC'273.15' for 4([-2, 27315])
* FRAC<<44, 7>> and equivalently FRAC'44/7' for 30([44, 7]); the former allows encoding indicators on the items, the latter is more readable.
  (maybe similar also for 43000)
* U16<<1, 2, 3>> for 65(h'000100020003'), etc for all typed arrays (U8, I32, F32, etc).
* tag 40 rolled into the prefixes for the other array tags: U16<<[2, 4, 8], [4, 16, 256]>> for 40([2, 3, 65(h'00020004...'))
* WGS84'48°N 16°E 117m' for 103([...]) (but consult with domain experts), maybe also 279
* OID'0.1.2.3' for 110/111/112 (but no concrete plan how to express the difference between the tags; in particular, how to prefix 112 in CDN)
* JSON<<{"a": 1}>> for 262('{"a":1}') with warning that it is lossy (similar to how <<>> is)
* HASH'sha2:00112233' for 18300-18811 (as with B16: if updates are possible)

Unclear whether anything should be done:
- bigfloats
- 26, 27, 39, 42; 43/44/45/46/47 (YANG), 104, 120: not sure how they work / didn't look them up in sufficient detail
- 32 (uri), 35 (regexp), 266/267(iri/-ref), 21065/21066(regexp): URI'foo' would just be 32("foo"), passing string just through) -- effectively it'd just be a name for the tag number, is that worth it?
- 41 (homogenous array), 63 (cbor sequence), 258 (set): same but for arrays / byte strings
- 38 (language tagged string): LANG<<"hi", "de", "ltr">> would just be 36(["hi", "de", true]) does barely more than just being a tet label.
- 265, 265, 268, 269, 270: maybe just roll into the fraction types?

Prefer not to:
- 33/34 (actually encoded b64url and b64 ... that's bound to get mixed up with the actually sensible B64U etc)

All others up to 279 are "probably there's no sensible way to use this" or "why would you ever use that tag".
