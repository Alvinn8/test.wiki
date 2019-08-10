# Overrides

File name: `overrides.json`

**root{}:**\
        **lessons[]:**\
                **\<A lesson override\>:**\
                        **date{}:** The date the override is present. (This may not implemented yet (not sure))\
                                **month:** The month of the date. 1 is January 12 is December (not 100% sure)\
                                **date:** The date of the month\
                        **lesson[]:**\
                                **<index 0>:** he weekday this override will show. 0 is Monday 6 is Sunday\
                                **<index 1>:** The lesson index, starting from 0\
                        **overrides{}:** The lesson "properties" that are changed in the overridden lesson\
        **days[]:**\
                **\<A day override\>:**\
                        **start:** The time the override will start\
                        **end:** The time the override will end\
                        **subject:** The subject to display when this override is shown\
                        **classroom:** The classroom to show when this override is shown\
                        **day:** The weekday this override will show. 0 is Monday 6 is Sunday\
                        **date{}:** The date the override is present. (Not implemented yet)\
                                **month:** The month of the date. 1 is January 12 is December\
                                **date:** The date of the month\

## Example

```json
{
    "lessons": [
        {
            "date": {
                "month": 6,
                "date": 12
            },
            "lesson"    : [2, 2],
            "overrides" : {
                "start"    : 730,
                "note"     : "The lesson starts 15 minutes later today",
                "material" : "Water bottle"
            }
        }
    ],
    "days": [
        {
            "start"     : 600,
            "end"       : 660,
            "subject"   : "Samling (skolstart)",
            "classroom" : "Aulan",
            "day": 0,
            "date": [8, 19]
        }
    ]
}
```