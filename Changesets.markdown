A changeset is a JSON array containing the change objects:

```
[
{ 
  action: addition || removal , 
  s: subjectUri, 
  p: propertyName, 
  o: valueOfProperty, 
  o_type: resource || literal 
}
]
```

- `addition` indicates a subject's property value is being added
- `removal` indicates a subject's property value is being removed
- `s` is the `uri` of the resource being updated
- `p` is the property being updated
- `o` is the value being updated
- `o_type` denotes whether `o` should be interpreted as a `uri` or a `literal` value
- `resource` indicates that the value is the uri of another object/resource in the system
- `literal` indicates that the value is a text, boolean, or numeric value

eg:

```
[
  {  
     action: "addition", 
     s: "openshare:user/john", 
     p: "name", 
     o: "John", 
     o_type: "literal"
  },
  { 
     action: "addition", 
     s: "openshare:user/john", 
     p: "organisation", 
     o: "openshare:org/acme", 
     o_type: "resource"
  },
]
```

###Example

Look for an entry like this:

```

{ action: 'addition', p: 'type', o: 'Organisation', o_type: 'literal' }

Record the subject (in .s) and use to find (store .s):

{ action: 'addition', s: s, p: 'ldapUrl', o_type: 'literal' }

```