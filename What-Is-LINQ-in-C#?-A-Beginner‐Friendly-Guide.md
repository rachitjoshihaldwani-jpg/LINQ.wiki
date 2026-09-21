# INTRODUCTION

When working with collections and data sources in C#, developers often need to filter, sort, search, group, and transform data. Traditionally, these tasks could require loops and additional code.

[LINQ](https://www.tpointtech.com/what-is-linq) provides a more expressive way to perform these operations directly in .NET languages such as C#. It can be used with in-memory collections and other LINQ-compatible data sources.

**What Is LINQ?**

LINQ stands for Language Integrated Query. It was introduced with .NET Framework 3.5 and C# 3.0.

The goal of LINQ is to provide a consistent query model for working with different types of data. In C#, LINQ functionality is available through the System.Linq namespace.

For example, suppose you have a list of numbers:

using System;
using System.Linq;

class Program
{
    static void Main()
    {
        int[] numbers = { 10, 15, 20, 25, 30 };

        var result = numbers.Where(n => n > 20);

        foreach (var number in result)
        {
            Console.WriteLine(number);
        }
    }
}

Output:

25
30

The Where() method filters the collection according to the specified condition.

**Why Use LINQ?**

LINQ can make common data operations shorter and easier to read.

Without LINQ, filtering a collection often requires manually writing a loop:

foreach (var number in numbers)
{
    if (number > 20)
    {
        Console.WriteLine(number);
    }
}

With LINQ:

var result = numbers.Where(n => n > 20);

This approach expresses the intention of the operation more directly.

LINQ also provides compile-time type checking and can work with arrays, collections, objects, XML, and database-related technologies.

Two Ways to Write LINQ Queries

LINQ queries can generally be written using two styles:

Query Syntax

Method Syntax

Both can be used to perform many of the same operations.

**1. LINQ Query Syntax**

Query syntax has a structure that resembles SQL.

For example:

using System;
using System.Linq;

class Program
{
    static void Main()
    {
        int[] numbers = { 5, 10, 15, 20, 25 };

        var result =
            from number in numbers
            where number > 10
            select number;

        foreach (var number in result)
        {
            Console.WriteLine(number);
        }
    }
}

Output:

15
20
25

A LINQ query commonly starts with from and can use clauses such as where, orderby, group, and select.

**2. LINQ Method Syntax**

Method syntax uses extension methods and lambda expressions.

The previous example can be written as:

var result = numbers.Where(number => number > 10);

Then:

foreach (var number in result)
{
    Console.WriteLine(number);
}

Method syntax is very common in modern C# applications because it works naturally with methods such as Where(), Select(), OrderBy(), and GroupBy().

LINQ Filtering with Where()

The Where() method is used to select elements that satisfy a condition.

var numbers = new[] { 10, 20, 30, 40, 50 };

var result = numbers.Where(n => n >= 30);

foreach (var n in result)
{
    Console.WriteLine(n);
}

Output:

30
40
50
Selecting Data with Select()

Select() is used to transform or project each element into another form.

For example:

string[] names = { "Rahul", "Amit", "Priya" };

var lengths = names.Select(name => name.Length);

foreach (var length in lengths)
{
    Console.WriteLine(length);
}

The query converts each name into its corresponding length.

Sorting Data with OrderBy()

LINQ can also sort data.

int[] numbers = { 40, 10, 30, 20 };

var result = numbers.OrderBy(n => n);

foreach (var number in result)
{
    Console.WriteLine(number);
}

Output:

10
20
30
40

For descending order, you can use:

var result = numbers.OrderByDescending(n => n);
Grouping Data with GroupBy()

GroupBy() allows related elements to be organized according to a key.

For example:

var students = new[]
{
    new { Name = "Amit", Marks = 80 },
    new { Name = "Rahul", Marks = 70 },
    new { Name = "Priya", Marks = 80 }
};

var groups = students.GroupBy(s => s.Marks);

foreach (var group in groups)
{
    Console.WriteLine("Marks: " + group.Key);

    foreach (var student in group)
    {
        Console.WriteLine(student.Name);
    }
}

Here, students are grouped according to their marks.

**LINQ with Collections**

One of the simplest ways to use LINQ is with collections such as lists and arrays.

For example:

var products = new List<string>
{
    "Laptop",
    "Mouse",
    "Keyboard",
    "Monitor"
};

var result = products
    .Where(p => p.Length > 5)
    .OrderBy(p => p);

foreach (var product in result)
{
    Console.WriteLine(product);
}

LINQ allows multiple operations to be combined into a readable chain.

LINQ and Different Data Sources

LINQ isn't limited to arrays and lists. Depending on the technology being used, it can work with various data sources, including:

Objects and collections
XML
ADO.NET data
Database-related data
Entity Framework
Other LINQ-compatible sources

The same general querying concepts can therefore be applied across different types of data.

**Advantages of LINQ**

**1. Cleaner Code**

Many filtering and transformation operations can be expressed in only a few lines.

**2. Better Readability**

LINQ makes the purpose of a data operation easier to understand.

**3. Type Safety**

C# provides compile-time type checking for LINQ expressions.

**4. Reusable Query Logic**

Queries can be composed and reused as part of application logic.

**5. Multiple Data Sources**

LINQ provides a consistent querying approach across different compatible data sources.

**LINQ Query Example**

Here's a complete example that combines filtering and sorting:

using System;
using System.Linq;

class Program
{
    static void Main()
    {
        int[] numbers = { 45, 10, 25, 60, 15, 30 };

        var result = numbers
            .Where(n => n > 20)
            .OrderBy(n => n);

        foreach (var number in result)
        {
            Console.WriteLine(number);
        }
    }
}

Output:

25
30
45
60

The query first filters values greater than 20 and then sorts the remaining values.

**LINQ vs Traditional Loops**

Traditional loops are still useful and sometimes provide better control over complex logic. LINQ is especially convenient when the task can be clearly expressed as a query.

For example:

var result = numbers
    .Where(n => n > 20)
    .Select(n => n * 2);

This clearly communicates two operations:

Select numbers greater than 20.
Multiply the selected values by 2.

The best approach depends on the problem, readability requirements, and the application's performance characteristics.

**Conclusion**

LINQ (Language Integrated Query) is an important feature of the .NET ecosystem that makes querying and transforming data more expressive in C#.

With operators such as Where(), Select(), OrderBy(), GroupBy(), Join(), and Count(), developers can perform many common data operations without writing lengthy loops.

The two main styles—query syntax and method syntax—give developers flexibility in how they express LINQ queries.

If you're learning C#, understanding LINQ is an important step toward working effectively with collections, databases, XML, and modern .NET applications.


