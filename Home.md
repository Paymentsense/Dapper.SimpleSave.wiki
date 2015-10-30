Dapper.SimpleSave simplifies the process of saving complex object hierarchies to a relational database.

* Find out more - documentation table of contents
* [[Get involved - how to contribute|https://github.com/Paymentsense/Dapper.SimpleSave/blob/master/contributing.md]]
* [[License|https://github.com/Paymentsense/Dapper.SimpleSave/blob/master/LICENSE]]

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