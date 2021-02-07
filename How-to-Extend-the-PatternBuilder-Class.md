## Extending PatternBuilder
It's possible to create a custom setting and  write your own implementation for handling it. This involves the following steps:
1. Write a class `MySpecification` that extends `SpecificationBase` and implements `TemplateSpecification`.
```typescript
import {
    SpecificationBase,
    TemplateSpecification,
    SpecificationData 
    } from "https://deno.land/x/regexbuilder/template-spec/template_specification.ts";

class MySpecification extends SpecificationBase implements TemplateSpecification {
    constructor(protected readonly data: SpecificationData) {
        super(data);
    }

    compose(template: string): string {}
}
```
2. Write the implementation details to handle your new setting in the `compose` method, reusing or overriding methods where needed.
```typescript
class MySpecification extends SpecificationBase implements TemplateSpecification {
    //--snip--

    compose(template: string): string {
        if (this.data.settings['mySetting'] === true) {
            // do something
        }
        // -- rest of the method goes here, see SpecificationBase.compose() --
    }
}
```
3. Pass the new specification as an argument to `build` or `buildAll` and custom setting to `settings` when building a new Pattern.

```typescript
import { Pattern } from 'https://deno.land/x/regexbuilder/patternbuilder/pattern.ts';
import { MySpecification } from "./my_specification.ts";

function main() {
    const re = Pattern.new()
        .settings({ template: '(foo)(?=bar)', mySetting: true }) // <-- Add setting
        .vars({ foo: 'moo', bar: 'baz' })
        .build(MySpecification); // <-- Pass specification
}
```
