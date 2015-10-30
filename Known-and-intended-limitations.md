Dapper.SimpleSave is not EF. Nor is it NHibernate. It's not intended to be.

It's intended to make it easier for people who've chosen to use Dapper to save objects to a database. It doesn't support lazy loading, code first, projection, or a whole host of other functionality you might expect to find in a fully realised ORM.

If you need that functionality you should use EF or NHibernate.

There are also more specific limitations relating to design decisions we've made whilst building Dapper.SimpleSave:

* You can't map a single object to multiple rows across several tables. Some ORMs support this but, like Dapper itself, we wanted Dapper.SimpleSave to be fast and simple to use. If you want to do this kind of thing you have a number of options:

    * The closest directly supported method is object composition with 1:1 relationships. E.g, a `UserDao` has a reference to an `OfficeNumberDao`, and an `OfficeNumberDao` is assigned to only one user.

    * You can create a `VIEW` across multiple tables in the database, then create a type in code that maps to it. You can then use this type to perform `INSERT`s and `UPDATE`s on the `VIEW` with Dapper.SimpleSave.

    * You can implement a mapping layer that takes the basic DAOs and maps them onto an object that represents your aggregate, and vice versa. [[Automapper|http://automapper.org/]] could make this really easy for you.

* Only `integer`, `long`, and `Guid` (`UNIQUEIDENTIFIER`) primary keys are supported at present. Primary key properties MUST be nullable. We never intend to support any J Random Datatypes as PKs. Nor do we intend to support compound keys (primary and foreign keys across multiple columns). We do intend to keep it simple.

* DAO types **must** have a primary key property marked as such with a `[PrimaryKey]` attribute.

* Only public read/write properties are saved.

* Circular reference chains are not supported and never will be.

* Database generated primary key values are only populated for objects in an immediate parent/child relationship, and not more distant ancestors. This is something we might consider improving in future.

This list probably isn't exhaustive so if you have questions, please ask on the Google Group - TODO: ADD LINK.