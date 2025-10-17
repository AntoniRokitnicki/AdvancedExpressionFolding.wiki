### @Main

Generates a main method for quick testing of any method through pseudo-annotation code completion.

https://github.com/user-attachments/assets/53ad15ef-2c32-4fe4-a857-d36114d020aa

#### How it works:
1. **Completion trigger**: Type `@Main` above any method to see completion suggestion
2. **Method generation**: Selecting `@Main` generates a `public static void main(String[] args)` method in the top-level class
3. **Parameter handling**: Creates local variables with default values for all required parameters
4. **Call strategy**: 
   - **Constructor**: Creates new instance with generated parameters
   - **Static method**: Calls directly with parameters
   - **Instance method**: Creates instance first, then calls method
   - **Non-void return**: Wraps call in `System.out.println()`

#### Code example:
```java
public class Person {
    private String name;
    
    public Person(String name) {
        this.name = name;
    }
    
    public void greet(String greeting) {
        System.out.println(greeting + " " + name);
    }
}
```

After `@Main` on `greet()`:
```java
public class Person {
    public static void main(String[] args) {
        String name = null;
        
        String greeting = null;
        new Person(name).greet(greeting);
    }
    
    private String name;
    
    public Person(String name) {
        this.name = name;
    }
    
    public void greet(String greeting) {
        System.out.println(greeting + " " + name);
    }
}
```

#### Parameter defaults:
- `int`, `long`, `byte`, `short` → `0`
- `boolean` → `false`
- `char` → `'\0'`
- `float` → `0.0f`
- `double` → `0.0`
- `String` and objects → `null`
- `java.util.Date` → `new java.util.Date()`
- `java.time.LocalDate` → `LocalDate.now()`
- `java.time.LocalDateTime` → `LocalDateTime.now()`
- `java.time.ZonedDateTime` → `ZonedDateTime.now()`
- Varargs → empty arrays (`new Type[]{}`)

#### Smart behavior:
- **Instance methods**: If the containing class has a constructor with parameters, those are also generated as variables
- **Cleanup**: Removes any existing main method before generating new one
- **Annotation removal**: The `@Main` pseudo-annotation is removed after generation
- **Formatting**: Adds proper spacing between constructor and method parameters

#### Notes:
- This is a development-time convenience feature, not a real annotation
- The generated main method is fully functional and can be run immediately
- Only works when `pseudoAnnotations` setting is enabled
- Designed for rapid prototyping and testing

### @Loggable

Adds lightweight entry and exit tracing around a method (or every method in a class) using `System.out.println`.

#### How it works:
1. **Completion trigger**: Type `@Loggable` on top of a method or class to see the completion proposal
2. **Toggle behavior**: Selecting `@Loggable` inserts logging; invoking the completion again removes the generated statements
3. **Entry message**: Prepends the first statement with `System.out.println("Entering <Class>.<method> …")`
4. **Exit message**: Appends `System.out.println("Exiting <Class>.<method>")` before every return (and at the end if no explicit return exists)
5. **Parameters**: Includes `name=value` pairs for every argument in the entry message
6. **Class-level usage**: Applying `@Loggable` to a class walks all inner classes, constructors, and methods, toggling logging for each

#### Code example:
```java
public class Calculator {
    @Loggable
    public int add(int left, int right) {
        return left + right;
    }
}
```

After accepting the completion:
```java
public class Calculator {
    public int add(int left, int right) {
        System.out.println("Entering Calculator.add" + " with args: " + "left=" + left + ", " + "right=" + right);
        System.out.println("Exiting Calculator.add");
        return left + right;
    }
}
```

### @TracingLoggable

Generates debugger log breakpoints instead of code so you can trace execution without modifying source.

#### How it works:
1. **Completion trigger**: Type `@TracingLoggable` above a method or class
2. **Breakpoint toggle**: Selecting the completion drops log-only breakpoints at the method entry (and directly before exit statements); invoking it again removes them
3. **Log message**: Uses the same `Entering/Exiting <Class>.<method>` format as `@Loggable`, including parameter values
4. **No suspension**: Breakpoints log messages with `SuspendPolicy.NONE`, so execution keeps running
5. **Class-level usage**: `@TracingLoggable` visits every method/constructor in the class hierarchy, creating or removing tracing breakpoints in bulk
6. **Cleanup guard**: If manual debugger log breakpoints already exist for the same method signature, the completion removes them instead of duplicating entries

#### Debugger example:
```
Log Message: "Entering Service.process with args: request=OrderRequest{id=42}"
Log Message: "Exiting Service.process"
```
