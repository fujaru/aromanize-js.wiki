This page documents how transliteration rulemap works. The rules are defined under `Aromanize.rules` object. This documentation is intended for developers to define new transliteration rules utilizing Aromanize transliteration engine.

## Hangul to Latin

```js
{
    hyphen: [String],
    cho: Object,
    cho2: [Object],
    jung: Object,
    jong: Object
}
```

#### hyphen
`since 0.1.5` `optional`

`string` Character used to hyphenate syllables.

#### cho
`since 0.1`

`Object` Character map for first consonant (초성).

#### cho2
`since 0.1.5` `optional`

`Object` When provided, this map will be used in place of `cho` for subsequent syllables in a word.

#### jung
`since 0.1`

`Object` Character map for middle vowel (중성)

#### jong
`since 0.1`

`Object` Character map for final consonant (종성). This map can also be used to match combination of final and first consonant of the next syllable. For example, `'ᆫᄅ': 'll'` changes final `n` to `l` and first `r` to `l`.
