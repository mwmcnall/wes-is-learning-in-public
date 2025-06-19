---
tags:
  - Qlik
  - Tutorial
  - WES_0005
aliases:
  - Combining Multiple Years of Data
  - Wes_0005
draft: "true"
---
113

---
# Combining Multiple Years of Data

This lesson assumes you understand:
- [[Qlik Tutorial - Loading Multiple Tables in a For Loop|Loading Multiple Tables in a For Loop]]
- Concatenation within Qlik
	- Mention of columns not needing to be the same like a SQL UNION?

---

## Current Shape of Data

Our data for this example is stored within the following files

- 2024_ProductName1file.csv
- 2025_ProductName1file.csv
- 2024_ProductName2file.csv
- 2025_ProductName2file.csv

---

## Definition of Done

Our goal is to learn how to dynamically read in similar files and combine their data effectively

- ProductName1file.csv
	- 2024 and 2025 data
- ProductName2file.csv
	- 2024 and 2025 data

---

## What's The Best Approach?

- What products matter?
- What years do we need to read in?
- Do we need to worry about if files don't match a specific pattern of data?
	- More or less columns expected?
	- What if there is an empty file?

---

Use variables to build the .csv name dynamically, assuming a consistent structure for the files
- vYear
- vProductName
- vFileName

Start / End of different products, complicate the above example *just* a little more
- Mapping Tables
- STILL doesn't exist? Logging tables

Saving as a QVD

Mapping table to add information to certain products after the fact
- Using the ProductName, could add some describe dimension about it, like color

---

# Combining Multiple Years of Data in Qlik - YouTube Script

## Introduction (45 seconds)

Welcome to this tutorial on combining multiple years of data in Qlik. Today, we'll focus specifically on concatenating separate datasets that span different time periods. If you've ever struggled with merging annual data files into a unified dataset, this video will provide you with the practical solutions you need.

## Understanding Concatenation in Qlik (1 minute 30 seconds)

Concatenation in Qlik allows us to combine rows from multiple tables that share the same field structure. Unlike joins that combine tables horizontally based on key fields, concatenation stacks tables vertically, appending records from one table below another.

Qlik offers three primary methods for concatenation:

1. **Automatic concatenation** - occurs when two tables have identical field names
2. **Forced concatenation** - using the CONCATENATE prefix before a LOAD statement
3. **Concatenation with mapping** - combining tables with different field structures

For working with annual data files, we'll focus on the first two methods as they're most applicable to our scenario.

## Scenario Overview (1 minute)

Let's consider our example scenario. We have product data spread across multiple files:

- 2024_ProductName1file
- 2025_ProductName1file
- 2024_ProductName2file
- 2025_ProductName2file

Our goal is to:

1. Combine 2024 and 2025 data for ProductName1
2. Combine 2024 and 2025 data for ProductName2
3. Ensure all data includes proper year identification

## Method 1: Basic Concatenation (2 minutes)

Let's start with the simplest approach using the CONCATENATE keyword. This works well when your files have identical field structures.

```
// First load the initial data table
LOAD
    ProductID,
    ProductName,
    Category,
    Sales,
    '2024' as Year  // Add explicit year field
FROM [lib://Data/2024_ProductName1file.qvd]
(qvd);

// Concatenate with subsequent year
CONCATENATE (ProductName1Data)
LOAD
    ProductID,
    ProductName,
    Category,
    Sales,
    '2025' as Year  // Add explicit year field
FROM [lib://Data/2025_ProductName1file.qvd]
(qvd);
```

Here we've loaded the 2024 data first, then used the CONCATENATE keyword to append the 2025 data. Notice we've added a 'Year' field to explicitly track the data source.

## Method 2: Using Wildcards for Multiple Files (2 minutes)

For more efficiency, we can use wildcards and a FOR loop to process multiple years:

```
FOR Each vYear in (2024,2025)
    // Load first product data
    IF $(vIndex) = 0 THEN
        LOAD
            ProductID,
            ProductName,
            Category,
            Sales,
            '$(vYear)' as Year
        FROM [lib://Data/$(vYear)_ProductName1file.qvd]
        (qvd);
    ELSE
        CONCATENATE (ProductName1Data)
        LOAD
            ProductID,
            ProductName,
            Category,
            Sales,
            '$(vYear)' as Year
        FROM [lib://Data/$(vYear)_ProductName1file.qvd]
        (qvd);
    ENDIF
    
    SET vIndex = $(vIndex) + 1;
NEXT vYear
```

This approach makes your script more dynamic and easier to maintain when adding new years.

## Method 3: Handling Multiple Products (2 minutes)

Now let's extend our solution to handle both products:

```
// Initialize counter
SET vIndex = 0;

// Process ProductName1 files
FOR Each vYear in (2024,2025)
    IF $(vIndex) = 0 THEN
        LOAD
            ProductID,
            ProductName,
            Category,
            Sales,
            'Product1' as ProductType,
            '$(vYear)' as Year
        FROM [lib://Data/$(vYear)_ProductName1file.qvd]
        (qvd);
    ELSE
        CONCATENATE (ProductData)
        LOAD
            ProductID,
            ProductName,
            Category,
            Sales,
            'Product1' as ProductType,
            '$(vYear)' as Year
        FROM [lib://Data/$(vYear)_ProductName1file.qvd]
        (qvd);
    ENDIF
    
    SET vIndex = $(vIndex) + 1;
NEXT vYear

// Process ProductName2 files
FOR Each vYear in (2024,2025)
    CONCATENATE (ProductData)
    LOAD
        ProductID,
        ProductName,
        Category,
        Sales,
        'Product2' as ProductType,
        '$(vYear)' as Year
    FROM [lib://Data/$(vYear)_ProductName2file.qvd]
        (qvd);
NEXT vYear
```

This script creates a single table containing data from both products across both years, with fields to identify the product type and year.

## Best Practices and Considerations (45 seconds)

When concatenating data in Qlik:

1. Ensure field structures are consistent across files or map fields appropriately
2. Add identifier fields (like Year, ProductType) to maintain data context
3. Consider using resident loads for preprocessing before concatenation
4. Use variables for dynamic file paths to increase script flexibility
5. Validate record counts before and after concatenation to ensure data integrity

## Conclusion (30 seconds)

You now have several approaches to combine multiple years of data in Qlik. Whether you're working with two files or dozens, these concatenation techniques will help you build unified datasets efficiently. For more advanced scenarios, consider exploring Qlik's additional data transformation capabilities such as mapping tables and preceding loads.

Thank you for watching, and I hope this helps you better manage your multi-year data in Qlik.