
## Writing documentation

### Documenting properties

#### Property Naming

Where a property has the same or similar function to another component, please use the same property name.

#### Property description

Component property documentation is created automatically from comments in the source code, and from the attributes such as `React.PropTypes`. Required properties will automatically be marked as such.

Comments take this form, before the `React.PropTypes` declaration:

```js
/**
 * The css class name of the root element.
 */
className: React.PropTypes.string,
```

##### Description wording

There is some reasonably standard wording across the property docs. You don't have to stick to it religiously if there's a better way to express the purpose of a particular property (and we haven't been so good at enforcing it on new components and props, so you'll see some variation in places), but please use it where appropriate:

`arrayOf` "An array of ..."
`bool` "If true, ..." (where default is false, or vice versa)
`element` "This is the ... to be displayed ..."
`function` "Callback function that is fired when ..."
`object` (style objects) "Override the inline-styles of ..."
`number` Description varies - try and follow a relevant equivalent property from another component.
`string` (className) "The css class name of ..." 
`string` (other) Description varies - try and follow a relevant equivalent property from another component.

#### Internal properties

Certain components will have properties that are not intended for public use, for example properties that are controlled by a parent component. These can be hidden from the documentation by adding the `@ignore` tag.

```js
/**
 * The material-ui theme applied to this component.
 * @ignore
 */
muiTheme: React.PropTypes.object.isRequired,
```
#### Deprecating properties

When a property is deprecated, it will be marked as such in the docs with a strikethrough on the property name, and "_Deprecated:_" before the deprecation description.

To deprecate a property, add:

```
import deprecated from '../utils/deprecatedPropType';
```
to the component source.

Wrap the the `PropType` with deprecated:

```js
/**
 * The subheader string that will be displayed at the top of the list.
 */

 subheader: deprecated(React.PropTypes.node,
 'Instead, nest the `Subheader` component directly inside the `List`.'),
```

The description should describe the alternate implementation.

