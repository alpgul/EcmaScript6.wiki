### ECMAScript 5 Constants
ECMAScript 5 sabit değer tanımlama
```javascript
Object.defineProperty(typeof global === "object" ? global : window, "PI", {
    value:        3.141593,
    enumerable:   true,
    writable:     false,
    configurable: false
})
```
* **enumerable:** property’nin sayılabilir yani in/of döngülerinde listelenebilir olduğunu işaret eden attribute.
* **writable:** property’nin yazılabilir olduğunu işaret eden attribute.
* **configurable:** property’nin üzerine yazılabilir/silinebilir olduğunu işaret eden attribute.