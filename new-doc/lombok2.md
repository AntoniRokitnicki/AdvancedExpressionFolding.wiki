1. @Builder:
```java
@Builder
public class ClassWithBuilder {
    private String name;
}
```
This folds the following code:
```java
public class ClassWithBuilder {
    private String name;
    
    public static ClassWithBuilderBuilder builder() {
        return new ClassWithBuilderBuilder();
    }
    
    static class ClassWithBuilderBuilder {
        private String name;
        
        public ClassWithBuilderBuilder name(String name) {
            this.name = name;
            return this;
        }
        
        public ClassWithBuilder build() {
            return new ClassWithBuilder();
        }
    }
}
```

2. @Getter and @Setter:
```java
@Getter @Setter
public class LombokGettersSetters {
    private String name;
    private int age;
}
```
This folds:
```java
public class LombokGettersSetters {
    private String name;
    private int age;

    public String getName() {
        return this.name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public int getAge() {
        return this.age;
    }

    public void setAge(int age) {
        this.age = age;
    }
}
```

3. @ToString:
```java
@ToString
public class ToStringExample {
    private String name;
    private int age;
}
```
This folds:
```java
public class ToStringExample {
    private String name;
    private int age;

    @Override
    public String toString() {
        return "ToStringExample(name=" + this.name + ", age=" + this.age + ")";
    }
}
```

4. @EqualsAndHashCode:
```java
@EqualsAndHashCode
public class EqualsHashCodeExample {
    private String id;
    private String name;
}
```
This folds:
```java
public class EqualsHashCodeExample {
    private String id;
    private String name;

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof EqualsHashCodeExample)) return false;
        EqualsHashCodeExample that = (EqualsHashCodeExample) o;
        return Objects.equals(id, that.id) && Objects.equals(name, that.name);
    }

    @Override
    public int hashCode() {
        return Objects.hash(id, name);
    }
}
```

5. @Data:
```java
@Data
public class DataExample {
    private String name;
    private int age;
}
```
This folds:
```java
public class DataExample {
    private String name;
    private int age;

    public String getName() {
        return this.name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public int getAge() {
        return this.age;
    }

    public void setAge(int age) {
        this.age = age;
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof DataExample)) return false;
        DataExample that = (DataExample) o;
        return age == that.age && Objects.equals(name, that.name);
    }

    @Override
    public int hashCode() {
        return Objects.hash(name, age);
    }

    @Override
    public String toString() {
        return "DataExample(name=" + this.name + ", age=" + this.age + ")";
    }
}
```

6. @Value:
```java
@Value
public class ValueExample {
    String name;
    int age;
}
```
This folds:
```java
public final class ValueExample {
    private final String name;
    private final int age;

    public ValueExample(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public String getName() {
        return this.name;
    }

    public int getAge() {
        return this.age;
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof ValueExample)) return false;
        ValueExample that = (ValueExample) o;
        return age == that.age && Objects.equals(name, that.name);
    }

    @Override
    public int hashCode() {
        return Objects.hash(name, age);
    }

    @Override
    public String toString() {
        return "ValueExample(name=" + this.name + ", age=" + this.age + ")";
    }
}
```

7. @NoArgsConstructor, @AllArgsConstructor, @RequiredArgsConstructor:
```java
@NoArgsConstructor
@AllArgsConstructor
@RequiredArgsConstructor
public class ConstructorExample {
    private final String id;
    private String name;
    private int age;
}
```
This folds:
```java
public class ConstructorExample {
    private final String id;
    private String name;
    private int age;

    public ConstructorExample() {
        this.id = null;
    }

    public ConstructorExample(String id, String name, int age) {
        this.id = id;
        this.name = name;
        this.age = age;
    }

    public ConstructorExample(String id) {
        this.id = id;
    }
}
```

8. @Log:
```java
@Log
public class LogExample {
}
```
This folds:
```java
public class LogExample {
    private static final java.util.logging.Logger log = java.util.logging.Logger.getLogger(LogExample.class.getName());
}
```

9. @Builder with @AllArgsConstructor:
```java
@Builder
@AllArgsConstructor
public class BuilderAllArgsExample {
    private String name;
    private int age;
}
```
This folds:
```java
public class BuilderAllArgsExample {
    private String name;
    private int age;

    public BuilderAllArgsExample(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public static BuilderAllArgsExampleBuilder builder() {
        return new BuilderAllArgsExampleBuilder();
    }

    public static class BuilderAllArgsExampleBuilder {
        private String name;
        private int age;

        BuilderAllArgsExampleBuilder() {
        }

        public BuilderAllArgsExampleBuilder name(String name) {
            this.name = name;
            return this;
        }

        public BuilderAllArgsExampleBuilder age(int age) {
            this.age = age;
            return this;
        }

        public BuilderAllArgsExample build() {
            return new BuilderAllArgsExample(name, age);
        }

        public String toString() {
            return "BuilderAllArgsExample.BuilderAllArgsExampleBuilder(name=" + this.name + ", age=" + this.age + ")";
        }
    }
}
```

10. @Getter(lazy=true):
```java
public class LazyGetterExample {
    @Getter(lazy=true)
    private final double[] extremelyExpensiveOperation = calculateExtreme();

    private double[] calculateExtreme() {
        // Expensive operation here
    }
}
```
This folds:
```java
public class LazyGetterExample {
    private final java.util.concurrent.AtomicReference<java.lang.Object> extremelyExpensiveOperation = new java.util.concurrent.AtomicReference<>();

    public double[] getExtremelyExpensiveOperation() {
        java.lang.Object value = this.extremelyExpensiveOperation.get();
        if (value == null) {
            synchronized(this.extremelyExpensiveOperation) {
                value = this.extremelyExpensiveOperation.get();
                if (value == null) {
                    final double[] actualValue = calculateExtreme();
                    value = actualValue == null ? this.extremelyExpensiveOperation : actualValue;
                    this.extremelyExpensiveOperation.set(value);
                }
            }
        }
        return (double[]) (value == this.extremelyExpensiveOperation ? null : value);
    }

    private double[] calculateExtreme() {
        // Expensive operation here
    }
}
```

11. @EqualsAndHashCode(callSuper = true):
```java
@EqualsAndHashCode(callSuper = true)
public class ChildClass extends ParentClass {
    private String childField;
}
```
This folds:
```java
public class ChildClass extends ParentClass {
    private String childField;

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof ChildClass)) return false;
        if (!super.equals(o)) return false;
        ChildClass that = (ChildClass) o;
        return Objects.equals(childField, that.childField);
    }

    @Override
    public int hashCode() {
        return Objects.hash(super.hashCode(), childField);
    }
}
```
