The documents used by Orthodox Presenter are written in JSON and are designed to be modular and extensible. The schema has the following fields:

| Field   | Description | Type |  Example |
|-----------|:------------:|:-------------:|:-------------:|
| title | Title of document | **Object** | `"title": {"eng": "Saved. Amen." }` |
| visible | Controls whether document should be collapsed | **Boolean** | `"visible": "false"` |
| enumerate | Controls whether verses should be number | **Boolean** | `"enumerate": "false"` |
| items | Contains ***user*** and ***text*** objects for responses | **Array** | ` "items": [{ "user": {"eng": "People"}, "text": { "eng": ["Saved. Amen. And with your spirit."] }}]` |
| user | User in ***items*** responsible for response | **Object** | `"user": {"eng": "People"}` |
| text | Response in ***items*** | **Object** | `"text": { "eng": ["Saved. Amen. And with your spirit."] }` |




Full example:

#### saved_amen.json
```json
{
    "title": {
        "cop": "Ⲥⲱⲑⲓⲥ ⲁ̀ⲙⲏⲛ",
        "eng": "Saved. Amen.",
        "ara": " خلصت حقا "
    },
    "tag": "standard",
    "items": [
        {
            "user": {
                "cop": "Ⲡⲓⲗⲁⲟⲥ",
                "eng": "People",
                "ara": "الشعب "
            },
            "text": {
                "cop": [
                    "Ⲥⲱⲑⲓⲥ ⲁ̀ⲙⲏⲛ: ⲕⲉ ⲧⲱ ⲡ̀ⲛⲉⲩⲙⲁⲧⲓ ⲥⲟⲩ."
                ],
                "eng": [
                    "Saved. Amen. And with your spirit."
                ],
                "ara": [
                    ".خلصت حقا ولروحك"
                ]
            }
        }
    ]
}
```