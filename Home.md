Dapper.SimpleSave simplifies the process of saving complex object hierarchies to a relational database.

* [[Find out more - documentation table of contents|Documentation]]
* [[Get involved - how to contribute|https://github.com/Paymentsense/Dapper.SimpleSave/blob/master/contributing.md]]
* Get involved in the discussion on our [Google Group](https://groups.google.com/forum/#!forum/dappersimplesave-developers)
* [[Report issues or provide feedback/suggestions|https://github.com/Paymentsense/Dapper.SimpleSave/issues]]
* [[License|https://github.com/Paymentsense/Dapper.SimpleSave/blob/master/LICENSE]]

**If instead (or in addition) you need to load complex object hierarchies from a relational database, check out [[Dapper.SimpleLoad|https://github.com/Paymentsense/Dapper.SimpleLoad]], which obviates the need to write complex and hard to maintain Dapper multi-mapping code.**

##Example

```c#
    [Table("[user].USER_MST")]
    public class UserDao
    {
        [PrimaryKey]
        public int? UserKey { get; set; }
        public Guid UserGUID { get; set; }
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public string Username { get; set; }
        public string Password { get; set; }
        public string PasswordSalt { get; set; }
        [Column("UserStatusKey")]
        [ManyToOne]
        public UserStatusEnum Status { get; set; }
        public string CountryCode { get; set; }
        public string PersonalMobileNumber { get; set; }
        public string BusinessMobileNumber { get; set; }
        [Column("OfficeNumberKey")]
        [OneToOne]
        [ForeignKeyReference(typeof(OfficeNumberDao))]
        public OfficeNumberDao OfficeNumber { get; set; }
        public string VirtualLineNumber { get; set; }
        public string EmailAddress { get; set; }
        public int PasswordFailureCount { get; set; }
        [ManyToOne]
        [Column("PositionKey")]
        public PositionDao Position { get; set; }
        [ManyToMany("[user].USER_DEPARTMENT_LNK")]
        public IList<DepartmentDao> Department { get; set; }
        [ManyToMany("[user].USER_ADDITIONAL_ROLES_LNK")]
        public IList<RoleDao> AdditionalRoles { get; set; }
        [ManyToMany("[user].USER_TEAM_LNK")]
        public IList<TeamDao> Team { get; set; }
    }

    ...

    var user = new UserDao {
        FirstName = "Marty",
        LastName = "McFly",
        Username = "marty.mcfly",
        Department = new List<DepartmentDao> {
            new DepartmentDao {
                Name = "Time Travel"
            }
        }
        ....
    }

    using (var connection = new SqlConnection(connectionString))
    {
        // INSERTs rows for UserDao, DepartmentDao, and other child objects
        // in the relevant tables.
        connection.Create(user);
    }
```

##Documentation

1. [[Getting Started|Getting-Started]]
2. [[How can Dapper.SimpleSave help me?|How-Dapper.SimpleSave-can-help-me]]
3. [[Tutorial: Saving data to a database|https://github.com/Paymentsense/Dapper.SimpleSave/wiki/Tutorial:-Saving-data-to-a-database]]
4. [[Configuring the behaviour of Dapper.SimpleSave with attributes|Configuring the behaviour of Dapper.SimpleSave with attributes]]
5. [[Transactions|Transactions]]
6. [[Extension method reference|Extension method reference]]
7. [[Dapper.SimpleSave and cardinality - 1:1, 1:N, N:1, and M:N relationships|Dapper.SimpleSave and cardinality]]
8. [[How does Dapper.SimpleSave work?|How Dapper.SimpleSave works]]
9. [[Known and intended limitations|Known and intended limitations]]
10. [[FAQ|FAQ]]