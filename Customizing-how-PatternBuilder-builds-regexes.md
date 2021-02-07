## Custom Template-Building Specification (Experimental)
You can write your own implementation of how to build patterns from template strings. This can allow you to add extra logic or simplify PatternBuilder's default specification to only include what you need.

To start with any custom specification has to implement the interface `TemplateSpecification`. This means it needs to have a `compose` method which takes a `string` parameter `template` and returns a `string`:
```typescript
interface TemplateSpecification {
    compose(template: string): string;
}
```

TODO

```typescript
import { Pattern } from './patternbuilder/pattern.ts';
import { SimpleSpecification } from "./template-spec/template_specification.ts";

function main() {
    const re = Pattern.new()
        .settings({ template: '(foo)(boo)', mySetting: true})
        .vars({foo: 'bar', boo: '{{baz}}'})
        .placeholders({baz: 'moo'})
        .build(SimpleSpecification);
    console.log(re);
}
```
