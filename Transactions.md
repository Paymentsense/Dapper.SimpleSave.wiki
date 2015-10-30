##Overview

All SQL operations performed by Dapper.SimpleSave occur within a transaction. If you do not pass in a transaction, and you are not operating within a TransactionScope, Dapper.SimpleSave will create a transaction to encapsulate all the operations required to create, update, or delete the object(s) you supply to one of its extension methods.

Due to the use of transactions, extension methods behave atomically regardless of how many SQL `INSERT`s, `UPDATE`s, and `DELETE`s are performed within the scope of an individual call: they'll either all succeed, or they'll all fail.

If a transaction fails for any reason an exception will be thrown. Often this will be a `SqlException`, but there are other things that can go wrong. For example, Dapper.SimpleSave does perform some basic validation checks on your entities, so don't assume you'll only see `SqlException`s out of these methods.

If you didn't supply a transaction, and are not operating within a `TransactionScope`, any error or exception in executing one of Dapper.SimpleSave's extension methods will cause the transaction SimpleSave created to rollback. Exceptions are then rethrown so that you can handle or report them in your own code.

If you did supply a transaction, or call an extension method within the bounds of a `TransactionScope` you are effectively taking responsibility for managing the transaction. In other words both committing the transaction and, in the event of an error, rolling it back must be done in your code. Dapper.SimpleSave will propagate any exceptions up to your code without taking any action beyond logging.

##Using external transactions

Dapper.SimpleSave supports external transactions in two ways:

1. You can supply an `IDbTransaction` <sup>([[more info|https://msdn.microsoft.com/en-us/library/system.data.idbtransaction(v=vs.110).aspx]])</sup> to any extension method you call.

2. You can use `TransactionScope` <sup>([[more info|https://msdn.microsoft.com/en-us/library/system.transactions.transactionscope(v=vs.110).aspx]])</sup> to manage transactions (recommended). In this case Dapper.SimpleSave will detect that a transaction is in progress and will behave exactly as if you'd passed an `IDbTransaction` into the extension method you called.

Considerations for debugging - transaction isolation levels



If you don't supply a transaction, instead leaving Dapper.SimpleSave to create it for you, either all the objects in the collection will be saved, or none of them will (if an error occurs). If a transaction is rolled back the exception that caused the rollback is rethrown so you'll know about it.

If you supply the transaction Dapper.SimpleSave will allow exceptions to bubble up to you but won't rollback when they occur - that responsibility becomes yours.

