---
tags:
  - Qlik/Script
  - Collection
  - WES_0001
---
Used within Qlik Scripting to iterate over values

```dataview
TABLE
FROM #Qlik/Script/Loops 
SORT file.name
```

### Loop

Do.... Loop
- Iterates one or more times until a condition is met

For.... Next
- Control statement is used when we know in advance the number of iterations we would like to perform

For Each... Next
- Contrary to `For... next`, For Each... Next will iterate a number of known times but instead of iterating through numbers, it ierates through values