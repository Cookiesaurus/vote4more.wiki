General `content` property:

```json
{
    "Questions": [
        {
            "title": "...",
            "type": "radio", // Valid values include "radio" or "multi"
            "options": [
                {
                    "OptionImg": "...",
                    "OptionName": "...",
                    "OptionDesc": "...",
                },
                {
                    "OptionImg": "...",
                    "OptionName": "...",
                    "OptionDesc": "...",
                },
                {
                    "OptionImg": "...",
                    "OptionName": "...",
                    "OptionDesc": "...",
                }
            ],
            "writeIn": "..." // Value may be omitted from presentation if write-ins are disabled for this ballot
        },
        {
            "title": "...",
            "type": "multi", // Multi means the *selection* array can contain more than 1 element
            "options": [
                {
                    "OptionImg": "...",
                    "OptionName": "...",
                    "OptionDesc": "...",
                },
                {
                    "OptionImg": "...",
                    "OptionName": "...",
                    "OptionDesc": "...",
                },
                {
                    "OptionImg": "...",
                    "OptionName": "...",
                    "OptionDesc": "...",
                }
            ],
            "writeIn": "..."
        }
    ]
}
```

Example 
```json
{
  selections: [ // Each selection maps to the original question via it's index, therefore, the order of questions must be preserved.
    [ 0 ],
    [ 1, 2 ],
    [ 1 ]
  ]
}
```