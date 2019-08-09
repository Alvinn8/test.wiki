# overrides

**root:**\
        **lessons[]:**\
                Documentation comming soon\
        **days[]:**\
                **\<A day override\>:**\
                        **start:** The time the override will start\
                        **end:** The time the override will end\
                        **subject:** The subject to display when this override is shown\
                        **classroom:** The classroom to show when this override is shown\
                        **day:** The weekday this override will show. 0 is Monday 6 is Sunday\
                        **date[]:** The date the override is present. (Not implemented yet)\
                                **<index 0>:** The month of the date. 1 is January 12 is December\
                                **<index 1>:** The date of the month\

## Example

```json
{
  "lessons" : [],
  "days"    : [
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