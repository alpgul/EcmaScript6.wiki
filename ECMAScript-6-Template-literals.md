```javascript
const firstName = 'Jane';
console.log(`Hello ${firstName}!
How are you
today?`);
// Output:
// Hello Jane!
// How are you
// today?
```
>
String değer içinde +değişken+ şeklinde tanımlama yerine daha basit ${değişken} şeklinde string ifadenin içinde tanımlama getirilerek basitleşmiştir
> 
Çok satırlı stringleri tanımlamada \n kullanılmasına gerek kalmadan basitleştirilmiştir. 
>
String tanımlamalarında (`) sola eğik tırnak kullanımı sayesinde (") ve (') sembolleri string tanımında kullanılabilmektedir.
>
Fonksiyon çağırmalarında  (`) sola eğik tırnak kullanılarak fonksiyon çağrıla bilmektedir. 
>
Ex:
```javascript
console.log(hello`test`);
```
>
String.raw string ifadelerin ham halde kullanmamızı saglayan komuttur \n,\t gibi ifadeleri kullanmamızı sağlar.
>
Ex:
```javascript
let rawString = String.raw`\t\tThis is not a\n multi-line string!`;
console.log(rawString);
// output: \t\tThis is not a\n multi-line string!
```
>
tagFunction`Hello ${firstName} ${lastName}!` şeklindeki fonksiyon çağırmada sabit değerler ve değişkenler olmak üzere iki veri grubu yollanır SABİT değerler başlangıçtaki string, iki değişken arasındaki stringler ve sondaki string değer olmak üzere bir array yollar.Değişkenler ${deger} şeklindeki belirtilenler değişken olarak algılanır ve bunları arraya atar.
```javascript
let firstName="f",
lastName="l";
function tag(literals, ...substitutions) {
    return literals[0]+//'Hello'
    literals[1]+//' '
    literals[2]+//'!'
substitutions[0]+//${firstName}
substitutions[1];//${lastName}
}
console.log(tag`Hello ${firstName} ${lastName}!`);
//output:Hello  !fl
```
