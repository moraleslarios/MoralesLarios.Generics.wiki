
# A complete Example
In my blog:
* In English:  http://puntonetalpunto.blogspot.com.es/2016/11/generic-iequalitycomparer-e.html
* In Spanish:  http://puntonetalpunto.blogspot.com.es/2016/11/generic-iequalitycomparer-s.html







# Introduction

This is a custom Generic IEqualityComparer implementation.
IEqualityComparer is a very important interface for comparer tasks in the LinQ world.¬¬ The next extended methods have an overload with this parameter type: Contains, Distinct, Except, Intersect, GrouBy, GroupJoin, Join, SecuenceEqual, ToDictionary, ToLookUp and Union.

In the LinQ world, generate the IEqualityComparer interface, is a tediously task and we don’t have sufficient time. Our generic class come for make things easier for ourselves.

* Classic IEqualityComparer Implementation (for fields)
* Generic IEqualityComparer Implementation (for fields)
* Classic IEqualityComparer Implementation (for expression)
* Generic IEqualityComparer Implementation (for Expression)
* Code GenericIEqualityComparer class


## Classic IEqualityComparer Implementation (for fields)

This example generate the different customers of a sequence.

Class Customer:

public class Customer
{
    public int     ID       { get; set; }
    public string  Name     { get; set; }
    public decimal Sales    { get; set; }
    public string  City     { get; set; }
 
 
 
    public static IEnumerable<Customer> GetData()
    {
        return new List<Customer>()
        {
            new Customer { ID = 1, Name = "Philips"   , Sales = 2000000m, City = "Madrid"   },
            new Customer { ID = 2, Name = "Pionner"   , Sales = 1000000m, City = "Berlin"   },
            new Customer { ID = 3, Name = "Renault"   , Sales = 2000000m, City = "Paris"    },
            new Customer { ID = 4, Name = "Sony Music", Sales =  500000m, City = "London"   },
            new Customer { ID = 5, Name = "Sony SCEE" , Sales = 2000000m, City = "Tokio"    },
            new Customer { ID = 6, Name = "Pepsi"     , Sales = 9000000m, City = "New York" },
            new Customer { ID = 6, Name = "LG"        , Sales = 2000000m, City = "Rome"     }
        };
    }
}

**Note**
Look, 2 last customers have same ID.

![](https://3.bp.blogspot.com/-jAiUmyYvFlY/WCzj2fefGvI/AAAAAAAAIrA/0wMdVodK2k0cDOOp6XeKm-LD8x_fk7PPACK4B/s1600/Img1.jpg)

If we call a Distinct LinQ Extension Method, the result would be a new sequence with 7 elements, would not found any distinct member. This is because Distinct compare instances for default, and all are different.


    using System;
    using System.Linq;
    using DAL;
    using static System.Console;
 
 
    namespace ConsoleClient
    {
        class Program
        {
            static void Main(string[] args)
            {
                var customers = Customer.GetData();
 
                WriteLine($"There are {customers.Count()} customers.");
 
                var customersDifferents = customers.Distinct();
 
                WriteLine($"There are {customersDifferents.Count()} DIFFERENT customers.");
 
                Console.Read();
            }
        }
    }


![](https://1.bp.blogspot.com/-Edb58iY2NVg/WCzkUvtsW4I/AAAAAAAAIrI/1gTAh2aDUH072A9rHce9AuBl5qVCBzAFwCK4B/s1600/Img2.JPG)

Now, we think a field or fields that differentiate our class. ID for example.  IEqualityComparer helps you to manage and improve the efficiency:

    public class CustomerForIDEqualityComparer : IEqualityComparer<Customer>
    {
        public bool Equals(Customer x, Customer y)
        {
            bool result = x.ID == y.ID;
 
            return result;
        }
 
        public int GetHashCode(Customer obj)
        {
            return obj.ID.GetHashCode();
        }
    }

For more information of IEqualityComparer classic implementation: Spanish - English

The IEqualityComparer class name tell us your purpose, different customers for a field ID. Could be more IEqualityComparer classes for different objective and different fields (ForCity, ForSales, etc), as we needed.

We use our IEqualityComparer class:

        static void Main(string[] args)
        {
            var customers = Customer.GetData();

            WriteLine($"There are {customers.Count()} customers.");

            var customersDifferents = customers.Distinct(new CustomerForIDEqualityComparer()).ToList();

            WriteLine($"There are {customersDifferents.Count()} DIFFERENT customers.");

            Console.Read();
        }


![](https://1.bp.blogspot.com/-DpsT3ICHNNw/WCzkyB6OksI/AAAAAAAAIrU/9wd2Coyu5vgSX6KlUwMy8a9GKwZfAL5HQCK4B/s1600/Img3JPG.JPG)

Good work, the result is fine because there are 2 customers with the same ID.



## Generic IEqualityComparer Implementation (for fields)

In this moment, we’ll donloaded the GenericEqualityComparer in nuget.

We have 2 posibility:

Through menu AddReference

![](https://2.bp.blogspot.com/-hS054BRd7ig/WCzlFnitRLI/AAAAAAAAIrc/j0HjNKN1_w4bFsoickWFcryV99w2GSE9wCK4B/s1600/Img4.JPG)

![](https://4.bp.blogspot.com/-5OfRXQh7fQA/WCzlQ35mr-I/AAAAAAAAIrk/N0Yh-ut-J7gHnJGeAyatE44TfhVJRb5cACK4B/s1600/Img5.jpg)


Or by Package Manager Console:

![](https://1.bp.blogspot.com/-V--ehWC80qQ/WCzleGuWImI/AAAAAAAAIrs/TwLCDwKxMOwq5q63kUu7XWr_qPEr-6DVACK4B/s1600/Img6.jpg)


![](https://2.bp.blogspot.com/-W1fvJo31xuk/WCzlmS8egyI/AAAAAAAAIr0/CWsoitNNL_gTmZw6JX7A2MUAstHdM2zRACK4B/s1600/Img7.jpg)

Install-Package MoralesLarios.GenericEqualityComparer

![](https://3.bp.blogspot.com/-NvAg7H9JY7w/WCzlz8tV07I/AAAAAAAAIr8/O0_E5N2kdr02X62qzR5Kdj0D-efPr47mwCK4B/s1600/Img8.jpg)

The namespace for the class is:

    using MoralesLarios.Generics;

We will make previous example, but we’ll use GenericEqualityComparer class. Remember this class isn’t only suitable for any customer field or any customer field’s combination also for any field class or any field’s combination of any class.

GenericEqualityComparer class has an overload with a Func<T, object> parameter, this type is the same that Select method (System.LinQ). 

Example:

        static void Main(string[] args)
        {
            var customers = Customer.GetData();

            // Field Generic Comparator
            Func<Customer, object> fieldComparator = customer => customer.ID;

            // Instanct GenericIEqualityComparerClass
            GenericEqualityComparer<Customer> genericCustomerIEqualityComparer
                = new GenericEqualityComparer<Customer>(fieldComparator);

            WriteLine($"There are {customers.Count()} customers.");

            var customersDifferents = customers.Distinct(genericCustomerIEqualityComparer).ToList();

            WriteLine($"There are {customersDifferents.Count()} DIFFERENT customers.");

            Console.Read();
        }

The first step is create the FieldComparator (Func<T, object>). With this variable we tell Field(s) is/are our virtual PK.

The second step is an instantiate the GenericEqualityComparer class. Your TypeParameter is Customer and your constructor parameter is the FieldComparator.

Result:

![](https://3.bp.blogspot.com/-b24FG-VNNpE/WCzmTH6wZpI/AAAAAAAAIsM/UHDZGFoN_eMTBwwpKLX5zdygHz8FZLj3wCK4B/s1600/Img9.jpg)


The same result, but it’s much readable.


The same code, but generic version, it is code online:

![](https://3.bp.blogspot.com/-ZQOIQ-DJyxo/WCzmu2ShlOI/AAAAAAAAIsY/sFSaRQjCW04xDgBmIkTTRUrFqjiKXHnPwCK4B/s1600/Img10.jpg)

























