## 1) Add the nuget package to your project

Search for package `ScribeGlossaryWriter` within nuget and add it to the solution containing the domain model.

Nuget package locations: `https://www.nuget.org/packages/ScribeGlossaryWriter`

## 2) Add the attributes to your domain classes.

**Aggregate Roots** include a header describing what they do and what module they belong:
```
    [AggregateRoot("Customer", "Someone who buys things", "Customer")]
    public class Customer
```

Properties that are labeled in their classes with Entity or ValueObject attributes will also be detected. 

Command Methods can also be labeled with a name and a purpose. The Domain Events that it fires can also be included.
```
        [CommandMethod("Update Profile", "Allow customer to update their name")]
        public void UpdateProfile(Name name)

        [CommandMethod("Checkout", "Customer checks out of the store", new[] { typeof(CustomerCheckoutEvent)})]
        public void Checkout()
```

**Entities** are labeled the same way. The only difference is entities within the class will not be detected. All else (Command Methods and Value Objects) works the same as Aggregate Root.

**Value Objects**, **Domain Services** and **Domain Events** each can be labeled with a Name and Definition.

## 3) Create the json glossary by executing powershell module. 

Download the source code from this repository. Navigate to the ~\Scribe\Implementation\netframework folder. Import the module and run the function Write-Glossary that takes in two parameters:
```
Write-Glossary source-of-dll output-file-with-path
```

This will generate a json file to the output file given.