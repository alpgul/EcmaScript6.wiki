Ecmascript 6 ile obje tanimla kısaltılmıştır ve nesneye ait özellik tanımlama basitleştirilmiştir.

```javascript
obj = { x, y } //ES6
obj = { x: x, y: y };//ES5
let obj = {
    foo: "bar",
    [ "baz" + quux() ]: 42//ES6
}
var obj = {
    foo: "bar"
};
obj[ "baz" + quux() ] = 42;//ES5
```
object içinde function tanimlama basitleştirilmiş
```javascript
obj = {
    foo:function (a, b) {
        …
    }
       }
```
yerine
```javascript
obj = {
    foo(a, b) {
        …
    }
       }
```
şeklinde kısaltılmıştır.

Unicode desteği genişletilmiştir.
```javascript
"𠮷".length === 2
"𠮷".match(/./u)[0].length === 2
"𠮷" === "\uD842\uDFB7"
"𠮷" === "\u{20BB7}"
"𠮷".codePointAt(0) == 0x20BB7
for (let codepoint of "𠮷") console.log(codepoint)
```