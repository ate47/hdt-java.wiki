An HDT can have different types of dictionary, the 2 mains are the

- The Four Sections Dictionary (FSD)
- The Multi Sections Dictionary (MSD)

## Four Sections Dictionary

This is the default dictionary implementation

*TODO: fill*

## Multi Sections Dictionary

This is the same as the FSD implementation, but reducing the sizes of the typed literals by compressing the types.

You need to insert the `dictionary.type=dictionaryMultiObj` option when using a generation tool to create an HDT with a MSD, it is also required to set the temporary dictionary option to a multihash dictionary with `tempDictionary.impl=multHash`

Leading to these options:

```
dictionary.type=dictionaryMultiObj
tempDictionary.impl=multHash
```

*TODO: fill*