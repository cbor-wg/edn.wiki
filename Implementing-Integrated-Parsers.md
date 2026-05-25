[Section 5.3 of draft-ietf-cbor-edn-literals](https://www.ietf.org/archive/id/draft-ietf-cbor-edn-literals-25.html#name-abnf-definitions-for-integr) contains information about a few integrated parsers and leaves the rest of the exercise to the reader.
This wiki page is intended to document a few more opportunities for integrated parsers.

## Integrated parser for dt/DT

[edn-abnf](https://github.com/cabo/edn-abnf) offers integrated parsers for a number of application-extensions.
Recently (release 0.5.33), dt/DT was added to the list.

To do this, first the grammar from [Section
5.2.3](https://www.ietf.org/archive/id/draft-ietf-cbor-edn-literals-25.html#figure-5)
was added to the implementation's [main ABNF](https://github.com/cabo/edn-abnf/blob/main/lib/parser/edngrammar.abnf.orig):

```
app-string-dt   = date-time

date-fullyear   = 4DIGIT
date-month      = 2DIGIT  ; 01-12
date-mday       = 2DIGIT  ; 01-28, 01-29, 01-30, 01-31 based on
                          ; month/year
time-hour       = 2DIGIT  ; 00-23
time-minute     = 2DIGIT  ; 00-59
time-second     = 2DIGIT  ; 00-58, 00-59, 00-60 based on leap sec
                          ; rules
time-secfrac    = "." 1*DIGIT
time-numoffset  = ("+" / "-") time-hour ":" time-minute
time-offset     = "Z" / time-numoffset

partial-time    = time-hour ":" time-minute ":" time-second
                  [time-secfrac]
full-date       = date-fullyear "-" date-month "-" date-mday
full-time       = partial-time time-offset

date-time       = full-date "T" full-time
```

Then the following glue ABNF was added:

```
app-string-dt-prefix = %s"dt" / %s"DT"
sq-app-string-dt = app-string-dt-prefix SQUOTE app-string-dt SQUOTE
raw-app-string-dt = app-string-dt-prefix app-string-dt-raw1
app-string-dt-raw1 = "`" (app-string-dt-raw2 / app-string-dt-raw1) "`"
app-string-dt-raw2 = [newline] app-string-dt
```

Finally, `sq-app-string-dt` and `raw-app-string-dt` were added to the
[`bstr` rule](https://github.com/cabo/edn-abnf/blob/main/lib/parser/edngrammar.abnftt#L170),
just as other integrated parsers had been added before.

Obviously, some processing needed to be added, so behind the curtains
the ABNF-supported processing code looks [like
this](https://github.com/cabo/edn-abnf/blob/main/lib/parser/edngrammar.abnftt#L556)
([abnftt](https://github.com/cabo/abnftt) notation):

```
app-string-dt-prefix = %s"dt" / %s"DT"
sq-app-string-dt = app-string-dt-prefix SQUOTE app-string-dt SQUOTE{def ast
    CBOR_DIAG::App_dt.decode(app_string_dt_prefix.text_value, app_string_dt.ast)
  end}
raw-app-string-dt = app-string-dt-prefix app-string-dt-raw1{def ast
    CBOR_DIAG::App_dt.decode(app_string_dt_prefix.text_value, app_string_dt_raw1.ast)
  end}
app-string-dt-raw1 = "`" (app-string-dt-raw2 / app-string-dt-raw1) "`"{def ast; elements[1].ast; end}
app-string-dt-raw2 = [newline] app-string-dt{def ast; elements[1].ast; end}

app-string-dt   = date-time{def ast; text_value; end}
```

The same decoder is used as for the isolated parser.

(Maybe we should introduce BQUOTE for some symmetry with DQUOTE and SQUOTE.
And maybe the call to the decoder could be factored out to `app-string-dt`.
Further comments welcome!)
