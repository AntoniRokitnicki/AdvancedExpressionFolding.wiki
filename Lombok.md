[video](https://www.youtube.com/watch?v=dKMWL3YJacU)

#### annotations:
`@Data,@Getter,@Setter,@EqualsAndHashCode,@ToString`

also
`@Serial,@Equals,@HashCode`

Annotations marked with a star suffix indicate partial implementation. 

For instance, `@ToString*` suggests that not all fields are utilized in the `toString` method.

## dirty
Since v1.0.52
Field level `@Getter` & `@Setter`. If method is doing something more that it should it's marked as dirty with `@Getter(dirty)` & `@Setter(dirty)`.

#### example:

[example file](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/LombokTestData.java)

[folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/testData/LombokTestData-folded.java)

![lombok-old](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/assets/3055326/37e8e683-ee07-45a8-b4f4-90ce0fee8108)
