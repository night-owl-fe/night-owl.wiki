* in操作符
* Object.keys()
* Object.getOwnPropertyNames()
* Object.hasOwnProperty()
* Object.getOwnPropertySymbols()

> in操作符

会遍历自身和原型链上所有可枚举的属性

> Object.keys()

得到自身所有可枚举的属性

> Object.getOwnPropertyNames()

得到自身所有可枚举和不可枚举的属性，不包括Symbol属性

> Object.getOwnPropertySymbols()

得到自身所有可枚举和不可枚举的Symbol属性

```
const proto = {
  x: 4,
  y: 5,
  [Symbol('u')]: 'u'
}

const obj = {
  a: 1,
  b: 2,
  [Symbol('d')]: 'd',
  __proto__: proto
}

Object.defineProperty(obj, 'c', {
  configurable: true,
  writable: true,
  enumerable: false,
  value: 3
})

Object.defineProperty(obj, Symbol('e'), {
  configurable: true,
  writable: true,
  enumerable: false,
  value: 'e'
})

Object.defineProperty(proto, 'z', {
  configurable: true,
  writable: true,
  enumerable: false,
  value: 6
})

Object.defineProperty(proto, Symbol('v'), {
  configurable: true,
  writable: true,
  enumerable: false,
  value: 'v'
})

// a b x y
for (let key in obj) {
  console.log(key)
}

// [ 'a', 'b' ]
console.log(Object.keys(obj))

// [ 'a', 'b', 'c' ]
console.log(Object.getOwnPropertyNames(obj))

// [ Symbol(d), Symbol(e) ]
console.log(Object.getOwnPropertySymbols(obj))

```