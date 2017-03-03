Welcome to the babel-plugin-transform-class wiki!

Here few hints about this babel `transform-class` plugin

## Polyfills

The most simple way to get the polyfills your target platform potentially needs with this plugin is probably to use [Polyfill.io](https://polyfill.io/v2/docs/):
```html
<script src="https://cdn.polyfill.io/v2/polyfill.min.js?features=Object.create,Object.assign"></script>
```

But if your prefer to fully control your polyfills, here some resources

### Object.create()

The minimum support of Object.create() as used by this plugin can be simply achieved via this little snippet:

```js
if (!Object.create) {
  Object.create = function (prototype) {
    function F() {}
    F.prototype = prototype;
    return new F();
  }
}
````

or this variant using the previously non official but widely supported `__proto__` property:

```js
if (!Object.create) {
  Object.create = function (prototype) {
    return {__proto__: prototype};
  }
}
```

See also

* [A little gist with minimum support of the 2nd argument](https://gist.github.com/AMorgaut/999bcd663d3895bfe3298a4e0835b8e1)
* [A faster Object.create polyfill that reuses F (doesn't support the 2nd argument to Object.create)](https://gist.github.com/petermichaux/1969792)
* The more complete [MDN Object.create() polyfill](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Object/create#Polyfill). It uses `Object.defineProperties()` for which ES3 platforms need a Polyfill so [here the one proposed by MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperties#Polyfill). 
* [Object.create() on Polyfill.io](https://polyfill.io/v2/docs/features/#Object_create)


### Object.assign()

Here a very minimum Object.assign() polyfill as used by this plugin (with only 2 arguments support & no return value)

```js
if (!Object.assign) {
  Object.assign = function(target, properties) {
    for (var key in properties) target[key] = properties[key];
  };
}
```

* The more complete [MDN Object.assign() polyfill](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Object/assign#Polyfill) (with better error handling & more).
* [Object.assign() on Polyfill.io](https://polyfill.io/v2/docs/features/#Object_assign)