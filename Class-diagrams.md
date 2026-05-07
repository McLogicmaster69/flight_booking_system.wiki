# Data Class
## Overview

This class is used to easily implement tables in the database. You do so by inheriting from `DataClass<T>` where `T` is the child class.

## Companion object

It is recommended to have a companion object attached to your class. Within this companion object, you should store `EMPTY` which is an empty instance of your data class. This will make it easier to run functions in the data class. Furthermore, it is recommended to have functions for querying the database, updating the record and deleting it. These functions should use your `EMPTY` variable and run the functions available in the base `DataClass`

## Properties overrides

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
```