## Static Methods

### hangulToLatin
`since 0.1`

```js
hangulToLatin(text, rule = 'rr')
hangulToLatin(options)
```

Converts Hangul to Romaja (Latin script).

**Options/Parameters:**

`text` `string` Source string.

`rule = 'rr'` `string` Romanization rule. See [[Transcription Rules]] for possible values.

### romanize
`since 0.1`

```js
romanize(text)
romanize(options)
```

Converts text to Romaja (Latin script). Conversion is done using default conversion rule.

This is an alias of [Aromanize.toLatin()](#toLatin)

**Options/Parameters:**

`text` `string` Source string.

### toLatin
`since 0.1`

```js
toLatin(text)
toLatin(options)
```

Converts text to Romaja (Latin script). Conversion is done using default conversion rule. If you wish to romanize using a specific romanization rule, please use [Aromanize.hangulToLatin()](#hangulToLatin).

**Options/Parameters:**

`text` `string` Source string.
