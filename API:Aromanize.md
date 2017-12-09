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

   `string` Romanization rule. See [[Transcription Rules]] for list of possible values. 

### romanize
`since 0.1`

```js
romanize(text, rule = 'rr')
romanize(options)
```

Converts text to Romaja (Latin script). 

This is an alias of [Aromanize.toLatin()](#tolatin)

**Options/Parameters:**

* text 

   `string` Source string.

* rule

   `string` Romanization rule. See [[Transcription Rules]] for list of possible values. 

### toLatin
`since 0.1`

```js
toLatin(text, rule = 'rr')
toLatin(options)
```

Converts text to Romaja (Latin script).

**Options/Parameters:**

* text

   `string` Source string.

* rule

   `string` Romanization rule. See [[Transcription Rules]] for list of possible values. 
