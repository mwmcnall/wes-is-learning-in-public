---
tags:
  - Qlik
  - Qlik/Script/Loops
  - Qlik/Examples
---
This method uses `SubStringCount()` along with `SubField()` to be able to individually iterate over a list with [[LearningInPublic/Resources/Professional/Qlik/Qlik Loops - For Loop]]

This is a work-around within [[LearningInPublic/Resources/Professional/Qlik/Qlik]] without having a list object to store multiple strings

```QlikScript
set values='a,b,c';

let commaCount=SubStringCount(values,',');

for i=1 to commaCount + 1

	let value=subfield(values,',', i);

next
```