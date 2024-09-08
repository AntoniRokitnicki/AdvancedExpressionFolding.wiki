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