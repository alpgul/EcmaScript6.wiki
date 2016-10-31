Array değerlerini tekil değişkenlere atama
```javascript
var list = [ 1, 2, 3 ];
var [ a, , b ] = list;
[ b, a ] = [ a, b ];
```
Örnek koddaki gibi a ve b tekil değişkenlerine arrayinin 0 ve 2 indilerindeki değerleri atadık daha sonra a ve b değişkenlerini yer değiştirdik.
```javascript
let obj = { first: 'Jane', last: 'Doe' };
let {first, last} = obj;
```
Bu örnektede first, last tekil değişkenlerine obj nesnesinindeki değerleri atadık.