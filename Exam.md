(1) Why does the following code print _null_ and not 6 or 10?

```
var i = 6;
function f() {
  console.log(i);
  var i = 10;
}
f();
```
