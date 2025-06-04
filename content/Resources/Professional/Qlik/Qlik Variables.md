---
tags:
  - Qlik
  - Collection
  - WES_0001
---
A [[Collection]] of Qlik Variables

%% DATAVIEW_PUBLISHER: start
```dataview
TABLE
FROM #Qlik/Variables 
SORT file.name
```
%%

| File                                                                                     |
| ---------------------------------------------------------------------------------------- |
| [[LearningInPublic/Resources/Professional/Qlik/Qlik Dollar-Sign-Expansion\|Qlik Dollar-Sign-Expansion]]             |
| [[LearningInPublic/Resources/Professional/Qlik/Qlik Error Variables\|Qlik Error Variables]]                         |
| [[LearningInPublic/Resources/Professional/Qlik/Qlik Value Handling Variables\|Qlik Value Handling Variables]]       |
| [[LearningInPublic/Resources/Professional/Qlik/Qlik Variable Naming Conventions\|Qlik Variable Naming Conventions]] |
| [[LearningInPublic/Resources/Professional/Qlik/Qlik Variables - ErrorMode\|Qlik Variables - ErrorMode]]             |

%% DATAVIEW_PUBLISHER: end %%

[[LearningInPublic/Resources/Professional/Qlik/Qlik]] **Variables** are data type agnostic! Dynamically typed. This includes expressions that we can expand

We can add variables from the Variables Overview when editing your app, or in the [[LearningInPublic/Resources/Professional/Qlik/Qlik Data Load Editor|Load Script]]

When you `SET` a variable, this value stays *constant* no matter what the end-User does. Meaning selections will not change it as it is a constant value

The `LET` command is evaluated at runtime

 You should always have a prefix for your variable names, this makes it easier to re-use and find, see [[LearningInPublic/Resources/Professional/Qlik/Qlik Variable Naming Conventions]]

System variables are system-defined and info about the Qlik Sense app, these are the values that are set within the default `Main` script in the Script editor

# Miscellaneous

If a variable is created w/in a script and then that data is loaded, that variable *cannot* be deleted from the app itself. Even if that variable is commented out from the script itself and re-ran, the variable will not disappear from the app itself. That variable does, however, become deletable after that point.

The `#` symbol can be used before a variable-name in dollar-expansion to tell Qlik, "Please represent this as a *numerical* value". By design, all Qlik variables are strings, but this is a way to communicate to the application to expect a numerical value.

# Variables and [[LearningInPublic/Resources/Professional/Qlik/Qlik Subroutines|Subroutines]]

When sending a variable into a subroutine, it is *not* necessary to [[LearningInPublic/Resources/Professional/Qlik/Qlik Dollar-Sign-Expansion|Dollar-Expand]] it. In-fact, this will cause a semantic error.

