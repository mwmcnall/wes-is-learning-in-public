---
tags:
  - Qlik
  - Tutorial
  - Obsidian/AdvancedSlides
  - Qlik/Subroutine
  - WES_0003
aliases:
  - When to use Subroutines
  - WES_0003
TutorialID: WES_0003
url:
---
TODO:
- [ ] Talk about INCLUDE with Qlik

---
# When to use Subroutines

[[Qlik Subroutines|Subroutine]]s:
- Keep your code DRY
	- [[DRY - Don't Repeat Yourself]]
- Solve a problem ONCE
	- [[SRP - Single Responsibility Principle]]
- Can take in parameters
- Can 'return' values by assigning variables in Qliks global memory

---

# When to Use Subroutines in Qlik

## Introduction

This Lesson covers:
- What subroutines are in Qlik and their basic syntax
- How we can abstract repetitive logic
- Practical use cases
- Using Qlik's global variables as "return values" from subroutines

note: Hi hello and happy timezone, my name is Wes, and welcome to the hows the whys and the when to use Subroutines in Qlik. If you find yourself re-using code within multiple sections of your app or sharing code between multiple apps, then subroutines should become a friend of ours, so let's invite them to the party

---

## What Are Subroutines in Qlik?

[Qlik Subroutine Documentation](https://help.qlik.com/en-US/qlikview/May2024/Subsystems/Client/Content/QV_QlikView/Scripting/ScriptControlStatements/Sub.htm#)

Basic Syntax:

```
SUB SubroutineName
    // Code to execute when the subroutine is called
END SUB

// Calling the subroutine
CALL SubroutineName
```

note: In Qlik, a subroutine is a named block of script that can be called from elsewhere in your load script. Think of them as mini-functions that help you organize and reuse code. As always, let's take a gander at the documentation [Link, explore, return] 

---

## Subroutine Characteristics

Subroutines in Qlik have some important characteristics to understand:

1. They must be defined before they are called
2. They can access and modify global variables
3. They don't accept parameters in the traditional sense
4. They don't directly return values (but can set global variables as "return values")
5. They can contain almost any valid Qlik script code

Let's look at a simple example:

```
SUB AddTimestamp
    LET vTimestamp = Now();
    TRACE Script execution time: $(vTimestamp);
END SUB

// Now we can call this anywhere in our script
CALL AddTimestamp;
```

With this subroutine defined, we can add timestamps throughout our script without repeating the code.

---

## Use Case 1: Abstracting a Loop with a Subroutine (3:30)

One of the most powerful uses for subroutines is abstracting complex or repetitive operations, like loops. Let's look at a real-world example.

Imagine you frequently need to process quarterly data files across different regions. Instead of writing similar loops multiple times, you can abstract this into a subroutine:

```
// Define the subroutine
SUB LoadQuarterlyData(vRegion, vYear)
    // Use variables that were set before calling the subroutine
    
    FOR vQuarter = 1 TO 4
        // Format with leading zeros
        LET vQuarterPadded = NUM($(vQuarter), '00');
        
        // Construct filename
        LET vFileName = '$(vRegion)_$(vYear)_Q$(vQuarterPadded).csv';
        TRACE Processing file: $(vFileName);
        
        IF FileSize('lib://Data/$(vFileName)') > 0 THEN
            [$(vRegion)_$(vYear)_Q$(vQuarter)]:
            LOAD
                Date,
                Product,
                Amount,
                '$(vRegion)' AS Region,
                $(vYear) AS Year,
                $(vQuarter) AS Quarter
            FROM [lib://Data/$(vFileName)]
            (txt, embedded labels, delimiter is ',');
            
            TRACE Loaded $(NoOfRows('$(vRegion)_$(vYear)_Q$(vQuarter)')) rows;
        ELSE
            TRACE File $(vFileName) not found, skipping...;
        ENDIF
    NEXT
END SUB

// Now we can call this subroutine multiple times
// First, set the variables
LET vRegion = 'North';
LET vYear = 2023;
CALL LoadQuarterlyData;  // Process North region

LET vRegion = 'South';
LET vYear = 2023;
CALL LoadQuarterlyData;  // Process South region

LET vRegion = 'West';
LET vYear = 2022;
CALL LoadQuarterlyData;  // Process West region from previous year
```

Notice how we've encapsulated all the loop logic in one place. If we need to modify how quarterly data is processed, we only need to update the subroutine once, and all calls to it will use the updated logic.

This approach also makes our main script much cleaner and easier to follow, as the detailed implementation is hidden within the subroutine.

---

## Use Case 2: Assigning "Return Values" Using Global Variables (5:30)

While Qlik subroutines don't have formal return values like functions in other languages, we can simulate this functionality using Qlik's global variable scope.

Let's create a subroutine that performs calculations and "returns" the results through global variables:

```
// Define a subroutine to calculate sales metrics
SUB CalculateSalesMetrics
    // Clear any previous return values
    SET vTotalSales = 0;
    SET vAvgSales = 0;
    SET vMaxSale = 0;
    SET vStatus = 'Failed';
    
    // Check if we have data to process
    IF NoOfRows('SalesData') > 0 THEN
        // Calculate metrics
        LET vTotalSales = Sum(Sales);
        LET vAvgSales = Avg(Sales);
        LET vMaxSale = Max(Sales);
        LET vStatus = 'Success';
    ENDIF
    
    // These variables are now available after the subroutine call
END SUB

// Load some sales data
SalesData:
LOAD * INLINE [
    Date, Product, Sales
    2023-01-15, Widget A, 1500
    2023-01-18, Widget B, 2300
    2023-01-22, Widget C, 1800
    2023-01-25, Widget A, 1650
];

// Call the subroutine to calculate metrics
CALL CalculateSalesMetrics;

// Now we can use the "returned" values
IF '$(vStatus)' = 'Success' THEN
    TRACE Analysis complete;
    TRACE Total Sales: $(vTotalSales);
    TRACE Average Sale: $(vAvgSales);
    TRACE Largest Sale: $(vMaxSale);
ELSE
    TRACE No data available for analysis;
ENDIF
```

This pattern effectively simulates return values from our subroutine. It's important to initialize the "return" variables at the beginning of the subroutine to ensure they're cleared from any previous calls.

---

## Use Case 3: Creating Reusable Data Transformation Logic (7:30)

Another excellent use case for subroutines is encapsulating complex data transformation logic that you might need to apply to multiple tables.

For example, let's create a subroutine that standardizes date formats across tables:

```
// Define a subroutine to standardize date fields
SUB StandardizeDateFields(vTableName, vDateField)
    // Temporary table name
    LET vTempTable = '$(vTableName)_Temp';
    
    // Create a temporary table with transformed dates
    [$(vTempTable)]:
    LOAD
        *,
        Date($(vDateField), 'YYYY-MM-DD') AS StandardDate
    RESIDENT [$(vTableName)];
    
    // Drop the original table
    DROP TABLE [$(vTableName)];
    
    // Rename the temp table to the original name
    RENAME TABLE [$(vTempTable)] TO [$(vTableName)];
    
    // Set a return value - count of processed rows
    LET vProcessedRows = NoOfRows('$(vTableName)');
END SUB

// Load some sample tables with different date formats
Sales:
LOAD * INLINE [
    OrderID, OrderDate, Amount
    1001, 01/15/2023, 1500
    1002, 01/28/2023, 2300
];

Purchases:
LOAD * INLINE [
    PurchaseID, PurchaseDate, Cost
    2001, 2023.01.05, 3500
    2002, 2023.01.22, 4200
];

// Standardize dates in both tables
LET vTableName = 'Sales';
LET vDateField = 'OrderDate';
CALL StandardizeDateFields;
TRACE Processed $(vProcessedRows) rows in Sales table;

LET vTableName = 'Purchases';
LET vDateField = 'PurchaseDate';
CALL StandardizeDateFields;
TRACE Processed $(vProcessedRows) rows in Purchases table;
```

This approach allows us to apply the same transformation logic to multiple tables without duplicating code.

---

## Best Practices and Common Pitfalls (9:00)

Before we conclude, let's review some best practices and common pitfalls when working with subroutines in Qlik:

**Best Practices:**

1. **Clear Documentation**: Always add comments to explain what your subroutine does, what variables it expects, and what "return values" it sets.

```
//===================================================
// Subroutine: ProcessDataFile
// Purpose: Loads and processes data from CSV files
// Expects: 
//   - vFileName: Full path to the file
//   - vTableName: Target table name
// Returns:
//   - vRowCount: Number of rows processed
//   - vStatus: 'Success' or error message
//===================================================
SUB ProcessDataFile
    // Subroutine code here
END SUB
```

2. **Initialize Variables**: Always initialize "return" variables at the start of the subroutine.
    
3. **Error Handling**: Include error handling in your subroutines to make them more robust.
    

```
SUB LoadDataFile
    // Initialize return values
    SET vStatus = 'Failed';
    SET vErrorMsg = '';
    
    // Check if file exists
    IF FileSize('$(vFileName)') = 0 THEN
        LET vErrorMsg = 'File not found: $(vFileName)';
        EXIT SUB;
    ENDIF
    
    // Try to load the file
    $(vTableName):
    LOAD * FROM [$(vFileName)]
    (txt, embedded labels, delimiter is ',');
    
    // Check if load was successful
    IF NoOfRows('$(vTableName)') > 0 THEN
        LET vStatus = 'Success';
    ELSE
        LET vErrorMsg = 'No data loaded from file';
    ENDIF
END SUB
```

**Common Pitfalls:**

1. **Variable Scope**: Remember that all variables in Qlik are global. Avoid using generic variable names that might conflict with other parts of your script.
    
2. **Nested Subroutines**: While you can call one subroutine from another, be cautious about deep nesting, as it can make debugging difficult.
    
3. **Table Context**: Be aware that Qlik's resident loads and joins depend on the current table context. If your subroutine manipulates tables, it might affect operations after the subroutine call.

---



---
## Conclusion (10:30)

In this tutorial, we've explored when and how to use subroutines in Qlik:

- We've seen how subroutines can abstract complex logic like loops, making your scripts more maintainable
- We've learned how to simulate return values using Qlik's global variables
- We've explored practical examples of reusable data transformation logic
- And we've covered best practices and common pitfalls to watch out for

Subroutines are powerful tools for organizing your Qlik scripts, especially as they grow in complexity. They promote code reuse, improve readability, and make maintenance easier by centralizing common operations.

When should you use subroutines? Consider them whenever you find yourself repeating similar code blocks, when you need to perform the same operation on multiple tables or files, or when you want to break down complex scripts into more manageable pieces.

I hope this tutorial has given you a clear understanding of how to leverage subroutines in your Qlik scripts. Thank you for watching, and happy scripting!