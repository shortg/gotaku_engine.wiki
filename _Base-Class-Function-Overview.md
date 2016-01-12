Gotaku Class overview:

All inherit from gotaku::Object
Classes in gotaku are created so that their instances can be represented as XML, SQL, and also displayed in a GUI with relative ease.  Some of these functions have static versions in addition to regular versions.  Typically, if a static version exists, the dynamic version should call the static version when executed. 

clone() – Copies an object.  

construct() – Creates an object of the same type with default settings.  Used in classes like fixed array to get all objects to be of the same type.

getVecNames() – Returns a list of the names of all of the vectors within a certain class.  In SQL, each vector is represented in a separate table from the main table so this function is used to determine what subtables (maintable_subtable) should exist in SQL.

getDependencyList() – Returns a list of all of the classes that a particular class of objects depends on.

getValues()/storeValues() – Retrieve and store member variable values respectively.  All of the variables are passed to and returned from this function as strings, objects, vectors of strings, and vectors of objects.  In SQL and XML, all basic types (int, string, char, bool) are stored as strings.  Objects are in turn stored as IDs.  

getValueLimit() – ValueLimit gives limitations on what values a member variable should be able to take.

getVariableInfo() – VariableInfo specifies information related to the variable like how it should be displayed and what it depends on.

checkValue() – Check whether the values stored in a member variable is valid or not.  In some cases, null may not be allowed as a value.

toString() – converts the object to a string if possible.

getType() – Returns the name of the class. 

getTypeAbbreviation() – Returns an abbreviated name of the class.  The abbreviated name should be two characters if possible or the first letter of each word in the class name.  If the abbreviation already exists, another abbreviation must be chosen.

getID() – Returns the id of the object, if it is an object with an id, otherwise an empty string.  At present, IDs are presently used in SQL.

getLabel() – Returns the label for the object, if it is an object that can have a label.  Some objects do not have a specially defined label and will just return a null pointer.  Label is mostly used as a way to display a representative value to the user.

setRoot() – Sets pointer to the root object.  Root pointers are typically used by objects defined in XML to access variables that lie above the present object.

setParent() – Sets pointer to parent object.  Parent pointers are typically used by objects defined in XML to access variables obtained in the parent object.

evaluate( ) – Evaluates operation with the object on the left-hand side or right-hand side.

getMemberList( ) – Return the list of members for the class.  Used in the scripting mode of the creator to determine what members a particular object has.
