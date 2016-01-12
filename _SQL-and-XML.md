XML/SQL

Classes that inherit from object should be made so they can be represented in XML and SQL.  This requires that all data within converted to or from either a string or an object in the getValues() and storeValues() functions, respectively.  

SQL

An object is represented in SQL as a table plus sub-tables (for vector values).  The table name is (CLASSNAME)_(SUBTABLENAME), where SUBTABLENAME is the variable name of the vector.  If a member variable is a map, this may require that the map be separated into two vectors and both vectors have the same order.  This is not required if the key to the map is an ID.

XML

An object is represented in XML as a open tag plus class name.  Member variables for the class are nested below the class.
