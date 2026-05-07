# Args
## `DestinationArgs`
### Overview

Defines a path between two destinations.

### Properties

`val startDestination: Int`

The start destination.
***

`val endDestination: Int`

The end destination.
***

## `GroupByArgs`
### Overview

Defines how a query is grouped.

### Properties

`val groupClause: String`

The clause used in the statement. `GROUP BY <clause>`.
***

`val havingArgs: HavingArgs? = null`

Optional HAVING args.
***

## `HavingArgs`
### Overview

Defines the HAVING in a GROUP BY.

### Properties

`val havingClause: String`

The clause used in the statement. `HAVING <clause>`.
***

`val havingArgs: List<Any?>`

Arguments used to replace any ? in the clause.
***

## `IndexArgs`
### Overview

Used to create an index for a table.

### Properties

`val indexName: String`

Name of the index.
***

`val columnName: String`

The name of the column being indexed. Use brackets for an index of multiple columns.
For example `(firstname, lastname)`.
***

## `JoinArgs`
### Overview

Defines how a query joins tables.

### Properties

`val joinType: String`

The type of join.
For example `INNER`.
***

`val rightTableJoin: String`

The right table used in the join.
***

`val leftTableJoinColumn: String`

The column being used in the left table.
***

`val rightTableJoinColumn: String`

The column being used in the right table.
***

`val joinSelectColumns: List<String> = emptyList()`

The columns being selected in the query from the right table.
***

`val leftTableJoin: String? = null`

OPTIONAL: The left table used in the join.
If left null, the table being queried will be used.
***

## `LimitArgs`
### Overview

Defines the `LIMIT` in a query.

### Properties

`val limitAmount: Int`

The number of rows returned.

## `MultipleJoinArgs`
### Overview

Defines multiple `JOIN` arguments in a query.
***

### Properties

`val joinArgs: List<JoinArgs>`

A list of `JOIN` arguments used in the query.
***

## `OrderArgs`
### Overview

A column used to order a query.

### Properties

`val orderColumn: String`

The column being ordered by.
***

`val ascending: Boolean = true`

If the order is ascending.
***

## `OrderByArgs`
### Overview

Defines how a query is ordered.

### Properties

`val orderArgs: List<OrderArgs>`

A list of order args for each column.
***

## `WhereArgs`
### Overview

Defines the `WHERE` argument in a query.

### Properties

`val whereClause: String`

The clause used in the statement. `WHERE <clause>`.
***

`val whereArgs: List<Any?>`

Arguments used to replace any ? in the clause.
***

# Columns
## `Column<T>`
### Overview

Defines a column within a table.

### Properties

`val name: String`

The name of the column.
***

`val sqlType: String,`
Information used to create the column, such as type and any additional properties.
***

### Example

```
val NAME = Column<String>("name", "STRING NOT NULL")
```

## `ColumnValue`
### Overview

Store a value retrieved from a column in a row in a table.

### Properties

`val table: String`

The table the value came from.
***

`val column: String`
The column the value came from.
***

`val columnVal: Any?`
The value.
***

# Data Class
## Overview

This class is used to easily implement tables in the database. You do so by inheriting from `DataClass<T>` where `T` is the child class. Each instance of a data class represents a row in a table. Also need to add an instance (recommended to use the EMPTY instance) to the list of tables `DatabaseManager` manages.

## Companion object

It is recommended to have a companion object attached to your class. Within this companion object, you should store `EMPTY` which is an empty instance of your data class. This will make it easier to run functions in the data class. Furthermore, it is recommended to have functions for querying the database, updating the record and deleting it. These functions should use your `EMPTY` variable and run the functions available in the base `DataClass`

## Columns

I highly recommend creating an `object` to store the columns used within a table. This `object` will make it much easier to reference columns that exist within a table. For example:

```
object GuestColumns {
    val ID = Column<Int>("id", "INTEGER PRIMARY KEY AUTOINCREMENT")
    val EMAIL = Column<String>("email", "VARCHAR NOT NULL")

    val ALL = listOf(ID, EMAIL)
    val COLUMN_NAMES = ALL.map { it.name }
}
```

The is an `ID` column and an `EMAIL` column, followed by two properties, `ALL` which gives a list of all columns (useful later), and `COLUMN_NAMES` which gives a list of all column names. I recommend using the above code as a template.

## Methods

`protected fun <K> castRowElement(row: Array<Any?>, column: Column<K>): K`

Casts an element from a row using a column.
***

`protected fun castDateRowElement(row: Array<Any?>, column: Column<*>): LocalDate`

Casts a date from a row using a column.
***

`protected fun castTimeRowElement(row: Array<Any?>, column: Column<*>): LocalTime`

Casts a time from a row using a column.
***

`fun update(): Int`

Updates the current row in the database.
***

`fun updateTable(values: Map<Column<*>, Any?>, whereArgs: WhereArgs): Int`

Updates rows in the table matching the given condition.
***

`fun delete(): Int`

Deletes the current row from the database.
***

```
fun queryDatabase(
        multipleJoinArgs: MultipleJoinArgs? = null,
        whereArgs: WhereArgs? = null,
        orderByArgs: OrderByArgs? = null,
        limitArgs: LimitArgs? = null,
        groupByArgs: GroupByArgs? = null,
    ): List<QueryResult<T>>
```

Queries the database.
***

`fun debugTable()`

Prints the contents of the table.
***

`fun insertIntoDatabase(ignore: Boolean = false): Int`

Inserts the current row into the table.
***

`fun generateToken(length: Int = 16): String`

Generates a random alphanumeric token.
***

`fun generateSecureToken(): String`

Generates a cryptographically secure token.
***

## Properties overrides

### Required

`abstract val tableName: String`

The name of the table being created and accessed.
***

`abstract val tableColumns: List<Column<*>>`

The columns that exist within the table. It would be useful to use the columns `object` created (for example, `GuestColumns.ALL`).
***

### Optional

`open val tableAdditionalSQL: String = ""`

Used to specify additional SQL that will be used when creating the table (such as `UNIQUE`).
***

`open val initialRows: List<T> = emptyList<T>()`

Used to specify the initial rows in the table. Can be used during testing.
***

`open val requiredTables: List<DataClass<*>> = emptyList<DataClass<*>>()`

Used to specify which tables are required to be created before the initial rows are added. This should only be used in testing as improper use can result in the database freezing.
***

`open val indexes: List<IndexArgs> = emptyList()`

Used to specify any indexes that exist within a table. Used to speed up search queries.
***

## Method overrides

### Required

`protected abstract fun mapDataToColumns(): Map<Column<*>, Any?>`

Maps data stored in variables in the data class to columns stored in the table.
***

`protected abstract fun mapRowToData(row: Array<Any?>): T`

Maps data retrieved from columns in a table to a variable.
***

`abstract fun debugData()`

Should be used to display to the console the state of the class.
***

### Optional

`open fun initTable()`

Is called once a table is initialised and all initial rows have been added.
***

## Example code

```
data class GuestData(
    override val id: Int = 0,
    var email: String = "",
) : DataClass<GuestData>(id) {
    override val tableName = "guests"
    override val tableColumns = GuestColumns.ALL

    override fun mapDataToColumns(): Map<Column<*>, Any?> =
        mapOf(
            GuestColumns.EMAIL to email,
        )

    override fun mapRowToData(row: Array<Any?>): GuestData =
        GuestData(
            id = castRowElement(row, GuestColumns.ID),
            email = castRowElement(row, GuestColumns.EMAIL),
        )

    override fun debugData() {
        println("Guest data: (\"$id\", \"$email\")")
    }

    companion object {
        val EMPTY: GuestData
            get() = GuestData()

        fun queryDatabase(
            multipleJoinArgs: MultipleJoinArgs? = null,
            whereArgs: WhereArgs? = null,
            orderByArgs: OrderByArgs? = null,
            limitArgs: LimitArgs? = null,
            groupByArgs: GroupByArgs? = null,
        ): List<QueryResult<GuestData>> =
            EMPTY.queryDatabase(multipleJoinArgs, whereArgs, orderByArgs, limitArgs, groupByArgs)

        fun updateTable(
            values: Map<Column<*>, Any?>,
            whereArgs: WhereArgs,
        ): Int = EMPTY.updateTable(values, whereArgs)

        fun delete(id: Int): Int = GuestData(id = id).delete()
    }
}