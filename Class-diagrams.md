# Data Class
## Overview

This class is used to easily implement tables in the database. You do so by inheriting from `DataClass<T>` where `T` is the child class.

## Companion object

It is recommended to have a companion object attached to your class. Within this companion object, you should store `EMPTY` which is an empty instance of your data class. This will make it easier to run functions in the data class. Furthermore, it is recommended to have functions for querying the database, updating the record and deleting it. These functions should use your `EMPTY` variable and run the functions available in the base `DataClass`

## Properties overrides

