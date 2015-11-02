##Overview

Dapper.SimpleSave is intended to support what EF users would call a "database first" scenario. I.e., you already have a database, and you want an easy way to get data in and out of it from a .NET application.

It doesn't do any kind of code or schema generation for you: you should already have a schema, and you'll write simple POCO entities from which Dapper.SimpleSave will save data to the database. These are also used by Dapper or Dapper.SimpleLoad to load data.

*If you are unfamiliar with Dapper, StackExchange's micro-ORM, it's highly recommended that you familiarise yourself with it by reading the docs at https://github.com/StackExchange/dapper-dot-net. (This will only take a few minutes so is definitely worth it.)*

Your general workflow in using Dapper.SimpleSave is:

1. Create database schema using your favourite tool, be that SSDT, SQL Server Management Studio, or whatever.

2. Define your POCO entities.

3. Decorate your POCO entities with attributes to allow Dapper.SimpleSave to generate SQL to save them.

4. Use the `IDbConnection` extension methods that Dapper.SimpleSave introduces to `INSERT`, `UPDATE`, and `DELETE` data in your database.

Each of these four steps is straightforward but you need to bear in mind that Dapper.SimpleSave is an extension, or a helper library, for Dapper.

It is **NOT** EF. It's much lower level and doesn't do many of the things, or support many of the scenarios, that EF does - nor is it intended to. Dapper.SimpleSave gives you more direct control, partly because you can easily fall back to using Dapper itself or even raw ADO.NET, but it also requires you to do more work.

## Creating the database

Let's say we have created a database with the simplified `[user]` schema shown in figure 1 below. As you can see, there are just four tables.

![Simplified user schema](images/SimplifiedUserSchema.png)

**Figure 1. Simplified user schema, showing how we map a user to departments and logins. (Right-click and *Open in new tab* for full size.)**

What we want to be able to do is save and load users. Loading is covered by the [[Dapper.SimpleLoad documentation|https://github.com/Paymentsense/Dapper.SimpleLoad]].

## Define POCO entities

Now we need to define POCO entities for the above. These are pretty simple, as you can see in the script below.

```c#
using System;
using System.Collections.Generic;

namespace SimpleSavePocoEntities
{
    public class UserDao
    {
        public int UserKey { get; set; }
        public Guid UserGuid { get; set; }
        public int EmployeeId { get; set; }
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public string Username { get; set; }
        
        //  More public properties here - we're going to ignore them because they're mostly not interesting
        
        //  Here are the interesting ones
        
        public IList<DepartmentDao> Departments {get; set;}
        public IList<LoginDao> Logins {get; set;}
    }
    
    public class DepartmentDao
    {
        public int DepartmentKey { get; set; }
        public string Name { get; set; }
        public string Description { get; set; }
        public bool IsExternal { get; set; }
        public bool IsSalesChannel { get; set; }
    }
    
    public class LoginDao
    {
        public int LoginKey { get; set; }
        public int UserKey { get; set; }
        
        //  This property represents a foreign key relationship against a table that, in this
        //  scenario, we don't care about.
        public int AllowedIpKey { get; set; }
        
        //  N.B. In the database this column is actually an INT. Dapper supports
        //  automatic mapping between C# enums and numeric columns in the database.
        //  The C# enum must extend the simple type most closely corresponding to
        //  the database numeric type. E.g., if your database column is an INT your
        //  C# enum should extend Int32 (the default).
        //
        //  If you need to map to a string in the database you must use a CustomPropertyTypeMap.
        //  See http://stackoverflow.com/questions/8902674/manually-map-column-names-with-class-properties/12615036#12615036
        //  for more information.
        //
        //  (Another possible solution is to use a shadow property to save and load the string value.
        //  E.g., http://stackoverflow.com/questions/6192512/store-enum-as-string-in-database)
        public UserLoginResultEnum LoginResultKey { get; set; }
        public string IpAddress { get; set; }
        public DateTimeOffset Timestamp { get; set; }
        
        //  Ignoring UpdateDate and UpdateUserKey because these are just audit columns
    }
    
    public enum UserLoginResultEnum : int
    {
       Success = 0,
       Failed = 1,
       PasswordFailed = 2,
       PasswordLocked = 3,
       AdministrativeLock = 4,
       RemoteAccessDenied = 5,
       RemoteAccessValidationPrompt = 6,
       AccountUnlocked = 7,
       UserIsImpersonated = 8,
       UserPasswordChanged = 9,
       PasswordHasBeenReset = 10
    }
}
```

Effectively they're just bags of properties, but note that both departments and logins are represented as lists.

In the case of departments this is interesting, because a user can be a member of multiple departments, but also departments can contain many users. In other words we have a many to many relationship between users and departments. In our schemas this is implemented using the `[user].[USER_DEPARTMENT_LNK]' table. In code we don't really want this extra level of indirection though. Apart from anything else it's just clunky. For every user, we just want a list of the departments of which they're a member and that's it.

To be honest this is now most of the work done, but we're still not ready to save these DAOs using SimpleSave because it would have no idea where to write them in the database, or how the relationships between them work. This is where the attributes come in.

##Decorating our POCO entities with attributes

Dapper.SimpleSave's attributes exist to allow us to give it enough information to generate valid SQL to save our objects in the database. It knows nothing about the database beyond what we tell it - it never looks at the meta-data itself.

This might sound complex but is actually pretty simple because it doesn't need to worry about a lot of the things that go to make up a typical SQL table definition. Constraints and indexes being two obvious examples.

Here's what it does care about:

* Primary keys
* Foreign key relationships between tables, and their cardinalities (one to many, many to one, etc.)
* Any properties that map to columns with a different name from the property name
* Any columns you don't want to save
* Any columns that should be treated as read only, or reference data (and, likewise, any tables that contain only reference - also referred to as static - data)
* Any column that is used to mark a row as being deleted

All we need to do is mark up our POCOs with attributes that correspond to any of the above. Let's take a look at these in more detail.

***Primary keys***

Every table that Dapper.SimpleSave writes to must have a single primary key column. Compound keys are not supported.

Furthermore, only columns of type INT and UNIQUEIDENTIFIER are supported as primary keys.

If you don't have a primary key column on your table, you'll need to add one.

If you do have a primary key column, and it isn't an INT or a UNIQUEIDENTIFIER, or it spans multiple columns, you'll need to redefine it against a single column that is either an INT or UNIQUEIDENTIFIER.

In many cases the values in primary key columns are generated by the database. For example, like this:

```sql
    ...
    [UserKey] INT NOT NULL IDENTITY(30,1)
        CONSTRAINT [PK_User_KEY] PRIMARY KEY,
    ...
```

Or like this:

```sql
    [ApplicationGUID] UNIQUEIDENTIFIER
        DEFAULT (newsequentialid()) ROWGUIDCOL NOT NULL,
    ...
    CONSTRAINT [PK_APPLICATION_MST] PRIMARY KEY NONCLUSTERED
        ([ApplicationGUID] ASC),
    ...
```
