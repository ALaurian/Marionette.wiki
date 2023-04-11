## OrchestratorConnection Class

The `OrchestratorConnection` class represents a connection to a MySQL database and provides methods to send and receive data from the database.

### Constructor

#### OrchestratorConnection(string databaseName, string UID, string password)

This constructor creates a new instance of the `OrchestratorConnection` class and initializes the connection to a MySQL database.

##### Parameters
- `databaseName`: A string containing the name of the database to connect to.
- `UID`: A string containing the user ID to use for the database connection.
- `password`: A string containing the password to use for the database connection.

### Fields

#### MySqlConnection Connection

This public field represents the connection to the MySQL database.

### Methods

#### ReceiveData(string tableName)

This method retrieves data from a specified table in the connected MySQL database.

##### Parameters
- `tableName`: A string containing the name of the table to retrieve data from.

##### Returns
- A `DataTable` object containing the retrieved data.

#### CloseConnection()

This method closes the connection to the MySQL database.
