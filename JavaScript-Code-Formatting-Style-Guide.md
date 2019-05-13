All the owners and the contributors must follow the guide below.

### Indent with two spaces.
```ts
while (true) {
  console.log('you\'re in deep loop')
}
```

### For any circumstance, don't use semicolons(';') and use it only when it is needed.
```ts
let a = 10
console.log(a)
;[1, 2, a].forEach(value => {}) // for the special cases, add a semicolon at the front of the line
```

### Use single quotes(' ') for the strings.
```ts
let str = 'WEBuffet'
`Let's download ${str}` // if variable mixing is needed, using backticks is recommended
```

### To enhance the readability, add whitespaces whenever it is possible.
```ts
  for (let i = 0; i < 10; i++) {}
//   ^      ^ ^  ^ ^ ^   ^    ^

  if (a === 10) {} // always compare the sameness with '===', never use '=='
//  ^  ^   ^   ^

  export default class WEBuffet {}
//                             ^

// don't insert a whitespace between the function/method name and the open brace
  function sayHello() {}
//                   ^

  sayHello() // also don't insert a whitespace when using a function/method

  let arr = ['apple', 'orange', 'grape']
//                   ^         ^
  let obj = {
    name: 'WEBuffet',
//       ^
    language: 'typescript'
//           ^
  }
```

### Always use curly braces even if there exists only a single line of code to make it efficient to add more codes afterward.
```ts
if (true) {
  console.log(true)
} else {
  console.log(false)
}
```

For the rules that are not mentioned above, follow [Google JavaScript Style Guide](https://google.github.io/styleguide/jsguide.html#formatting).