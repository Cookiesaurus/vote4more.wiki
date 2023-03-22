The `Ballot` table contains the question info for a ballot while the `Vote` table contains the selection info provided by the user for the same ballot. This relationship is why ballots are immutable after the editing stage.

How will you specify which offices, candidates, and ballot initiatives are in each ballot?

Each *option* can have their *candidate's* name specified in the `OptionName` or `OptionDesc`.

### `Ballot` Table Example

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
        },
        // More entries can exists below..
    ]
}
```

### `Vote` Table Example

Each selection maps to the original question via it's index, therefore, the order of questions must be preserved.
 
```json
{
  "selections": [
    [ 0 ],
    [ 1, 2 ],
    [ 1 ]
  ]
}
```