---
tags:
  - Qlik/Script
  - Collection
  - WES_0001
---
Used within Qlik Scripting to iterate over values

%% DATAVIEW_PUBLISHER: start
```dataview
TABLE
FROM #Qlik/Script/Loops 
SORT file.name
```
%%

| File                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------ |
| [[Resources/Qlik/Qlik Examples - Iterating Over a List of Strings.md\|Qlik Examples - Iterating Over a List of Strings]] |
| [[Resources/Qlik/Qlik Loops - For Loop.md\|Qlik Loops - For Loop]]                                                       |
| [[Tutorials/Qlik Tutorial - For Loop.md\|Qlik Tutorial - For Loop]]                                                      |
| [[Tutorials/Qlik Tutorial - Multiple For Loops.md\|Qlik Tutorial - Multiple For Loops]]                                  |

%% DATAVIEW_PUBLISHER: end %%
### Loop

Do.... Loop
- Iterates one or more times until a condition is met

For.... Next
- Control statement is used when we know in advance the number of iterations we would like to perform

For Each... Next
- Contrary to `For... next`, For Each... Next will iterate a number of known times but instead of iterating through numbers, it ierates through values