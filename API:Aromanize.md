## Static Methods

### hangulToLatin
`since 0.1`

```js
hangulToLatin(text, rule = 'rr')
hangulToLatin(options)
```

Converts Hangul to Romaja (Latin script).

**Options/Parameters:**

* text

  `string` Source string.

* rule

   `string` Romanization rule. Possible values are: `rr`, `rr-translit`. See [[Transcription Rules]] for more info. 

### romanize
`since 0.1`

```js
romanize(text, rule = 'rr')
romanize(options)
```

Converts text to Romaja (Latin script). Conversion is done using default conversion rule.

This is an alias of [Aromanize.toLatin()](#tolatin)

**Options/Parameters:**

* text 

   `string` Source string.

* rule

   `string` Romanization rule. Possible values are: `rr`, `rr-translit`. See [[Transcription Rules]] for more info. 

### toLatin
`since 0.1`

```js
toLatin(text, rule = 'rr')
toLatin(options)
```

Converts text to Romaja (Latin script). Conversion is done using default conversion rule. If you wish to romanize using a specific romanization rule, please use [Aromanize.hangulToLatin()](#hangultolatin).

**Options/Parameters:**

* text

   `string` Source string.

* rule

   `string` Romanization rule. Possible values are: `rr`, `rr-translit`. See [[Transcription Rules]] for more info. 
