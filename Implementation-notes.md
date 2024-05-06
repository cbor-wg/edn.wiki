## Creating floating point representations

### Decimal

For floating point data the algorithm https://tc39.es/ecma262/multipage/ecmascript-data-types-and-values.html#sec-numeric-types-number-tostring is used, but with one modification; -0.0 is honored. [[Anders Rundgren's JavaScript implementation][]]

### Hexadecimal

\[copy recent discussion from cbor@]

## Ingesting floating point representations

Most platforms have a well-known way to ingest the form of decimal floating point numbers used by EDN.
For ingesting hexadecimal floating point, see discussion about hexadecimal floating point creation above.

## References

[Anders Rundgren's JavaScript implementation][] and [notes][Anders' notes]

[Anders Rundgren's JavaScript implementation]: https://github.com/cyberphone/CBOR.js#cborjs 
[Anders' notes]: https://cyberphone.github.io/CBOR.js/doc/#main.diagnostic