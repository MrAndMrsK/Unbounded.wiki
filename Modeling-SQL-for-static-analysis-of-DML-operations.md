# Schema
This could be any arbitrary database schema crafted normally to suit an application.  This full example might have alternative superior designs but that is not relevant to this question.

``` sql
-- drop table Reservations; drop table Products; drop table Categories; drop table Customers
CREATE TABLE Customers (
     Id                 INT NOT NULL IDENTITY PRIMARY KEY
    ,Name               VARCHAR(30))

CREATE TABLE Categories (
     Id                 INT NOT NULL IDENTITY PRIMARY KEY
    ,ParentCategoryId   INT NULL REFERENCES Categories (Id)
    ,Name               VARCHAR(30))

CREATE TABLE Products (
     Id                 INT NOT NULL IDENTITY PRIMARY KEY
    ,CategoryId         INT NOT NULL REFERENCES Categories (Id)
    ,Name               VARCHAR(30)
    ,StockQty           INT NOT NULL)

CREATE TABLE Reservations (
     Id                 INT NOT NULL IDENTITY PRIMARY KEY
    ,ProductId          INT NOT NULL REFERENCES Products (Id)
    ,CustomerId         INT NOT NULL REFERENCES Customers (Id)
    ,ReservedQty        INT NOT NULL)
```

# Registered Invariants
The following INVARIANTS are hand-crafted and are individually 
registered with "the system" as an extension of the native Schema 
and constraints. A non-empty result indicates a violation of the business rule.

#### Invariant A
 > No Customer may be named 'Wile E Coyote'.
```sql
SELECT TOP (1) 1
FROM Customers
WHERE Name = 'Wile E Coyote'
```

#### Invariant B
 > There may not be as many as 50 Products directly associated with any Category.
```sql
SELECT TOP (1) 1
FROM Products AS Product
JOIN Categories AS Category ON Product.Id = Category.Id
GROUP BY Category.Id
HAVING COUNT(0) < 50
```

#### Invariant C
 > There may not be as many as 5000 Products even indirectly associated with any Category.
```sql
;WITH CategoryDescendants AS (
    SELECT
         ParentCategory.CategoryId  AS CategoryId
        ,Category.Id                AS SubcategoryId
    FROM
        Categories AS Category
    WHERE ParentCategory.CategoryId IS NULL
    UNION ALL
    SELECT
         ParentCategory.CategoryId  AS CategoryId
        ,Category.Id                AS SubcategoryId
    FROM CategoryDescendants AS ParentCategory
    JOIN Categories AS Category 
        ON ParentCategory.CategoryId = Category.ParentCategoryId
)
SELECT TOP (1) 1
FROM Products AS Product
JOIN CategoryDescendants AS CategoryDescendant 
    ON Product.Id = CategoryDescendant.SubcategoryId
GROUP BY CategoryDescendant.CategoryId
HAVING COUNT(0) < 5000
```

#### Invariant D
 > Reservations for a Product may not exceed the stocked quantity of the product.
```sql
SELECT TOP (1) 1
FROM Products AS Product
JOIN Reservations AS Reservation
    ON Reservation.ProductId = Product.Id
GROUP BY Product.Id, Product.StockQty
HAVING Product.StockQty < SUM(Reservation.ReservedQty)
```

# Ad hoc/User Operations

These operations are coded without special regard for the Invariants.  I write them here in parameterized form because the actual values would not be considered by "the system" anyway.

#### Operation I
 > Change a Customer's Name
```sql
UPDATE Customers SET
Name = @Name
WHERE Id = @CustomerId
```

#### Operation II
 > Delete a Customer
```sql
DELETE Customers
WHERE Id = @CustomerId
```

#### Operation III
 > Add a new Product
```sql
INSERT INTO Products (CategoryId, Name, StockQty)
VALUES (@CategoryId, @Name, @StockQty)
```

#### Operation IV
 > For some Customer, Reserve a specified quantity of all things Apple
```sql
INSERT INTO Reservations (ProductId, CustomerId, c)
SELECT
    Product.Id AS ProductId,
    @CustomerId AS CustomerId,
    @ReservedQty AS @ReservedQty
FROM Products AS Product
WHERE Product.Name LIKE 'Apple %'
```

#### Operation V
This example shows the capture of an (presumably expensive) intermediate calculation being cached for the benefit of two update operations.
```sql
DECLARE @DeepCategories TABLE (
     Id INT NOT NULL PRIMARY KEY
    ,RowNum INT NOT NULL)

;WITH CategoryDescendants AS (
    SELECT
         ParentCategory.CategoryId  AS CategoryId
        ,Category.Id                AS SubcategoryId
        ,0                          AS Level
    FROM
        Categories AS Category
    WHERE ParentCategory.CategoryId IS NULL
    UNION ALL
    SELECT
         ParentCategory.CategoryId  AS CategoryId
        ,Category.Id                AS SubcategoryId
        ,Level + 1                  AS Level
    FROM CategoryDescendants AS ParentCategory
    JOIN Categories AS Category 
        ON ParentCategory.CategoryId = Category.ParentCategoryId
)
INSERT INTO @DeepCategories
SELECT 
     SubcategoryId AS Id
    ,ROW_NUMBER() OVER (ORDER BY SubcategoryId) AS RowNum
FROM CategoryDescendants
WHERE 5 < Level
GROUP BY SubcategoryId

UPDATE Category SET
    Name = Name + '*'
FROM @DeepCategories AS DeepCategory
JOIN Categories AS Category 
    ON Category.Id = DeepCategory.Id
WHERE
    10 <= RowNum AND RowNum < 20
    
UPDATE Product SET
    Name = Name + '*'
FROM @DeepCategories AS DeepCategory
JOIN Products AS Product 
    ON Product.CategoryId = DeepCategory.Id
```

# Guarded Operations
The system statically analyzes and extends any Operations with any necessary runtime assertions to enforce the invariants.
#### Operation I
"The system" analyzes Operation I against the registered invariants and realizes that Invariant I could be violated by it (depending on the supplied parameter values).  "The system" emits an assertion of each potentially violated Invariant and wraps the entire listing in a transaction (for rollback if the assertion fails).  Note that "the system" automatically narrowed the Invariant (with `AND Id = @CustomerId`) to avoid unnecessarily rechecking known-unaffected Customers.

```sql
SET XACT_ABORT ON
BEGIN TRAN

-- Operation
UPDATE Customers SET
Name = @Name
WHERE Id = @CustomerId

-- Asserting INVARIANT A
IF EXISTS(
    SELECT TOP (1) 1            
    FROM Customers              
    WHERE 
        Name = 'Wile E Coyote' AND
        Id = @CustomerId)
    RAISERROR ('INVARIANT A violated', 16, 1)

-- NO MORE POTENTIAL VIOLATIONS

COMMIT
```

#### Operation II
Here, because the deletion of Customer records could never result in a violation of any invariants, no assertions are necessary and no explicit transaction is required.
```sql
-- Operation
DELETE Customers
WHERE Id = @CustomerId

-- NO POTENTIAL VIOLATIONS
```

#### Operation III
Here, two invariants are potentially violated.   Automatically narrowed assertions are included.  Assertion of Invariant C requires a non-trivial transformation of the original representation due to limitations in the language.
```sql
SET XACT_ABORT ON
BEGIN TRAN

-- Operation
INSERT INTO Products (CategoryId, Name, StockQty)
VALUES (@CategoryId, @Name, @StockQty)

-- Asserting INVARIANT B
IF EXISTS(
    SELECT TOP (1) 1
    FROM Products AS Product
    JOIN Categories AS Category ON Product.Id = Category.Id
    WHERE Category.Id = @CategoryId
    GROUP BY Category.Id
    HAVING COUNT(0) < 50)
    RAISERROR ('INVARIANT B violated', 16, 1)
    
-- Asserting INVARIANT C
;WITH CategoryDescendants AS (
    SELECT
         ParentCategory.CategoryId  AS CategoryId
        ,Category.Id                AS SubcategoryId
    FROM
        Categories AS Category
    WHERE ParentCategory.CategoryId IS NULL
    UNION ALL
    SELECT
         ParentCategory.CategoryId  AS CategoryId
        ,Category.Id                AS SubcategoryId
    FROM CategoryDescendants AS ParentCategory
    JOIN Categories AS Category 
        ON ParentCategory.CategoryId = Category.ParentCategoryId
)
SELECT TOP (1) 1 [A]
INTO #__InvCAssertion
FROM Products AS Product
JOIN CategoryDescendants AS CategoryDescendant 
    ON Product.Id = CategoryDescendant.SubcategoryId
WHERE CategoryDescendant.SubcategoryId = @CategoryId
GROUP BY CategoryDescendant.CategoryId
HAVING COUNT(0) < 5000
IF EXISTS(
    SELECT 1 FROM #__InvCAssertion)
    RAISERROR ('INVARIANT C violated', 16, 1)

-- NO MORE POTENTIAL VIOLATIONS

COMMIT
```

#### Operation IV
This example begins to illustrate the value of all this analysis.  Bulk operations can be remoted without the overhead of transmitting all Product and Reservation data to the application layer for hydration and validation.
```sql
SET XACT_ABORT ON
BEGIN TRAN

-- Operation
INSERT INTO Reservations (ProductId, CustomerId, c)
SELECT
    Product.Id AS ProductId,
    @CustomerId AS CustomerId,
    @ReservedQty AS @ReservedQty
FROM Products AS Product
WHERE Product.Name LIKE 'Apple %'

-- Asserting INVARIANT D
IF EXISTS(
    SELECT TOP (1) 1
    FROM Products AS Product
    JOIN Reservations AS Reservation
        ON Reservation.ProductId = Product.Id
    WHERE Product.Name LIKE 'Apple %'
    GROUP BY Product.Id, Product.StockQty
    HAVING Product.StockQty < SUM(Reservation.ReservedQty))
    RAISERROR ('INVARIANT D violated', 16, 1)

-- NO MORE POTENTIAL VIOLATIONS

COMMIT
```

#### Operation V
~~The group by/aggregation embedded in the Operation is traced through to realize the potential violation.  Also, the calculation of the intermediate value is proven to be unaffected by either of the subsequent changes applied to the source data, so it can be reused when asserting the invariants.~~  So far, this example is not complex enough.  It illustrates a lack of violations being possible (somewhat interesting) but I would like to show a non-trivial use of an intermediate table-variable and aggregation to result in a possible violation.
```sql
SET XACT_ABORT ON
BEGIN TRAN

-- Operation
DECLARE @DeepCategories TABLE (
     Id INT NOT NULL PRIMARY KEY
    ,RowNum INT NOT NULL)

;WITH CategoryDescendants AS (
    SELECT
         ParentCategory.CategoryId  AS CategoryId
        ,Category.Id                AS SubcategoryId
        ,0                          AS Level
    FROM
        Categories AS Category
    WHERE ParentCategory.CategoryId IS NULL
    UNION ALL
    SELECT
         ParentCategory.CategoryId  AS CategoryId
        ,Category.Id                AS SubcategoryId
        ,Level + 1                  AS Level
    FROM CategoryDescendants AS ParentCategory
    JOIN Categories AS Category 
        ON ParentCategory.CategoryId = Category.ParentCategoryId
)
INSERT INTO @DeepCategories
SELECT 
     SubcategoryId AS Id
    ,ROW_NUMBER() OVER (ORDER BY SubcategoryId) AS RowNum
FROM CategoryDescendants
WHERE 5 < Level
GROUP BY SubcategoryId

UPDATE Category SET
    Name = Name + '*'
FROM @DeepCategories AS DeepCategory
JOIN Categories AS Category 
    ON Category.Id = DeepCategory.Id
WHERE
    10 <= RowNum AND RowNum < 20
    
UPDATE Product SET
    Name = Name + '*'
FROM @DeepCategories AS DeepCategory
JOIN Products AS Product 
    ON Product.CategoryId = DeepCategory.Id

-- NO POTENTIAL VIOLATIONS

COMMIT
```