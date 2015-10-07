## Arrays

### Initialize your arrays
If you can know in advance the size of an array, it is important to initialize it with the correct size.It is much better to pre-allocate the space for your array instead of mutating the size while you are filling it.  
```js
let myArray = new Array(1000);
for (let i = 0; i < 1000; i++) {
  myArray[i] = i;
}
```

## Numbers
Unlike a lot a programming languages, JavaScript only has one number type. All numbers are stored in the [64-bit double-precision floating-point format](https://en.wikipedia.org/wiki/Double-precision_floating-point_format).  

### Bitwise operators
In JavaScript, the [bitwise operators](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Operators/Bitwise_Operators) always convert the operands to 32-bit integers before the operation.  
This property can be used to cast a number to int (if the number is smaller than 2^32):
```js
var a = 3.65;
a | 0; // 3
var b = -12.694;
b | 0; // -12
```
It is similar to Math.floor for positive numbers under 2^32 but is faster. On the other hand it does not give the same results for negative numbers than Math.floor that gives always the value under the current number and so Math.floor(-12.694) yields to -13!