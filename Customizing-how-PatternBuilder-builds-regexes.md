## Custom Template-Building Specification (Experimental)
You can write your own implementation of how to build patterns from template strings. This can allow you to add extra logic or simplify PatternBuilder's default specification to only include what you need.

To start with, any custom specification has to implement `TemplateSpecification`. This means it needs to have a `compose` method which takes a `string` parameter `template` and returns a `string`:
```typescript
interface TemplateSpecification {
    compose(template: string): string;
}
```
Next a new builder can be instantiated where you provide a custom specification as an argument. Note you will need to set some initial values for the `settings`, `vars`, and `placeholders`, though they will be replaced with the actual values you add when you call the PatternBuilder methods as usual:

```typescript
const builder = new PatternBuilder(
    new MyCustomSpecification({
        settings:{template:'',flags:''},
        vars:{},
        placeholders:{}
}));

builder
    .settings({template: 'foo'})
    .vars({foo: 'bar'})
    .build();
```
