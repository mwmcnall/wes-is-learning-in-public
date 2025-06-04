---
tags:
  - Qlik
  - WES_0003
aliases:
  - Subroutines
  - Subroutine
---
A **Subroutine** is [[LearningInPublic/Resources/Professional/Qlik/Qlik Script]]'s answer to methods / functions / etc. from other scripting / programming languages
# Basic Syntax

```QlikScript
// There are NO typings necessary in Qlik.
SUB SubRoutineName(mOptionalArgument1,mOptionalArgument2)
/*
	Doc String area

	Args:
	- mOptionalArgument1 - 
	- mOptionalArgument2 - 
*/

// Do not forget the ';'
END SUB;
```

# Returning from Subroutines

Qlik does not have the concept of Scope. Everything is global.

Therefore, a [[LearningInPublic/Resources/Professional/Qlik/Qlik Variables|variable]] can be used to 'return' from a subroutine

# Examples

[[Qlik Subroutines Example Collection]]

Check [[LearningInPublic/Resources/Professional/Qlik/Qlik Meta Subroutine Categories]] for a breakdown of example subroutines
