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

<script src="https://gist.github.com/bartread/6afdcafbec3c5f567ba2.js"></script>

