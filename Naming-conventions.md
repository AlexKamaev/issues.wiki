## Methods/Enums/Public Fields/Public Properties/Namespaces

:ballot_box_with_check: use `PascalCasing` for names of classes, methods, enumerations, public fields, public properties, namespaces:.
```C#
public class ClientActivity {
    public void ClearStatistics () {
        //...
    }
    public void CalculateStatistics () {
        //...
    }
}
```

## Local Variable/Parameters
:ballot_box_with_check: use `camelCasing` for names of local variables, parameters.
```C#
public class UserLog {
    public void Add (LogEvent logEvent) {
        int itemCount = logEvent.Items.Count;
        // ...
    }
}
```
:x: do not use Hungarian notation or any other type identification in identifiers.
```C#
// Correct
int counter;
string name;
 
// Avoid
int iCounter;
string strName;
```

## Constants
:x: do not use Screaming Caps for constants or readonly variables.
```C#
// Correct
public static const string ShippingType = "DropShip";
 
// Avoid
public static const string SHIPPINGTYPE = "DropShip";
```

Variables and fields that can be made const should always be made `const`.

If `const` isn’t possible, `readonly` can be a suitable alternative.

Prefer named constants to magic numbers.

### Abbreviations
:x: avoid using Abbreviations.

Exceptions: abbreviations commonly used as names, such as Id, Xml, Ftp, Uri
```C#
// Correct
UserGroup userGroup;
Assignment employeeAssignment;
 
// Avoid
UserGroup usrGrp;
Assignment empAssignment;
 
// Exceptions
CustomerId customerId;
XmlDocument xmlDocument;
FtpHelper ftpHelper;
UriPart uriPart;
```
:ballot_box_with_check: use `PascalCasing` for abbreviations 3 characters or more (2 chars are both uppercase).
```C#
HtmlHelper htmlHelper;
FtpTransfer ftpTransfer;
UIControl uiControl;
```

### No Underscores
:x: do not use Underscores in identifiers.

Discuss: private fields, static fields, etc

```C#
// Correct
public DateTime clientAppointment;
public TimeSpan timeLeft;
 
// Avoid
public DateTime client_Appointment;
public TimeSpan time_Left;
```

### Type Names
:ballot_box_with_check: use predefined type names instead of system type names like Int16, Single, UInt64, etc.
```C#
// Correct
string firstName;
int lastIndex;
bool isSaved;
 
// Avoid
String firstName;
Int32 lastIndex;
Boolean isSaved;
```

### Implicit Types
:ballot_box_with_check: use implicit type var for local variable declarations.

Exception: primitive types (int, string, double, etc) use predefined names.
```C#
var stream = File.Create(path);
var customers = new Dictionary();
 
// Exceptions
int index = 100;
string timeSheet;
bool isCompleted;
```

### Noun Class Names
:ballot_box_with_check: use noun or noun phrases to name a class.

```C#
public class Employee {
}

public class BusinessLocation {

}
public class DocumentCollection {
}

```

## Interfaces
:ballot_box_with_check: use prefix interfaces with the letter I.  Interface names are noun (phrases) or adjectives.
```C#
public interface IShape {
}

public interface IShapeCollection {
}

public interface IGroupable {
}
```
