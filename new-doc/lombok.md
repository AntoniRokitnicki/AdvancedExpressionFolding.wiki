
### @Builder
Folds a builder pattern implementation into a single annotation.

LombokTestData.java:
```java
class ClassWithBuilder {
    private String name;
    class ClassWithBuilderBuilder {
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

LombokTestData-folded.java:
```java
@Builder class ClassWithBuilder {
    private String name;
}
```

### @Getter
Folds getter methods into a single annotation.

LombokTestData.java:
```java
public class LombokGetters {
    LombokTestData data;
    boolean ok;

    public LombokTestData getData() {
        return data;
    }

    public boolean isOk() {
        return ok;
    }
}
```

LombokTestData-folded.java:
```java
@Getter public class LombokGetters {
    LombokTestData data;
    boolean ok;
}
```

### @Setter
Folds setter methods into a single annotation.

LombokTestData.java:
```java
public class LombokSetters {
    LombokTestData data;
    boolean ok;

    public void setData(LombokTestData data) {
        this.data = data;
    }

    public void setOk(boolean ok) {
        this.ok = ok;
    }
}
```

LombokTestData-folded.java:
```java
@Setter public class LombokSetters {
    LombokTestData data;
    boolean ok;
}
```

### @Serial
Folds serialVersionUID declaration into an annotation.

LombokTestData.java:
```java
public class LombokTestData {
    private static final long serialVersionUID = 1234567L;
    // ...
}
```

LombokTestData-folded.java:
```java
@Serial public class LombokTestData {
    // ...
}
```

### @ToString
Folds toString() method implementation into an annotation.

LombokTestData.java:
```java
public class ToStringFull {
    LombokTestData data;
    boolean ok;

    @Override
    public String toString() {
        return "ToStringFull{" +
                "data=" + data +
                ", ok=" + ok +
                '}';
    }
}
```

LombokTestData-folded.java:
```java
@ToString public class ToStringFull {
    LombokTestData data;
    boolean ok;
}
```




### @EqualsAndHashCode
### @Equals
### @HashCode
### @Data
### @Value
### @NoArgsConstructor
### @AllArgsConstructor
### @RequiredArgsConstructor
### @Log
### @Constructor
### @LightValue

