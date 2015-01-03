## Database Abstraction
Chicoco's database abstraction, DAO (data access object), implement a singleton class that extends PDO. The DAO class provide several methods.

* **setSql($sql)**: Specify the SQL command.
* **doSelect()**: Execute a SELECT command into the database.
* **doInsert()**: Execute a INSERT command into the database.
* **doUpdate()**: Execute a UPDATE commando into the database.

Chicoco's DAO allow the use of prepared SQL it's possible set params into de SQL commands

* **addParam($key, $value, $type = PDO::PARAM_STR)**: Add one param identified by "_key_" with value "_value_" and type "_type_". The type must be one of the [PDO::PARAM_*](http://php.net/manual/en/pdo.constants.php) constants.
* **clearParams()**: clear all params added previously.

See the following example, that search an specific user with the user_id:

    class UserDao extends Chicoco\Dao
    {
         public function getUser($user_id) {
            $this->setSql('SELECT * FROM user WHERE user_id = :user_id');
            $this->clearParams();
            $this->addParam(':user_id', $user_id, PDO::PARAM_INT);
            $this->doSelect();
            return $this->_result;
        }
    }

### Conecting to database
To connect to database is necesary define the host, user and password into the configuration file placed in **conf/** directory.

    [Common]
    database.engine = mysql
    database.host = localhost
    database.dbname = chicoco_db
    database.username = chicoco_user
    database.pass = chicoco_pass

With this configuration ready, you can create the first model class. Create your database class into **model/** directory.

