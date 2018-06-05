Optimised reads

```javascript
Aventador.read(() => {}); 
```
Optimised writes

```javascript
Aventador.write(() => {});
```

Kills a scheduled job. 

```javascript
Aventador.kill(<ref>); 
```

Register an element.
```javascript
   Aventador.register.menuBar = document.querySelector('.menubar');
```

Get Element 
```javascript
const menuBar = Aventador.e.menuBar();
```

Action callback if present

```javascript
Aventador.e.menuBar(({write}) => {
    write(e => void e.style.background = 'yellow');
});
```
Action callback if absent 

```javascript
Aventador.e.menuBar(({write}) => {
    write(e => void e.style.background = 'yellow');
},({e}) => {
    console.log('Element is absent');
});
```


Get unique id by given names.

```javascript
Aventador.e.menuBar.queryId('first-second') // An array of Ids that start with first-second-?
```
Optimised reads

```javascript
Aventador.e.menuBar.read(e => void console.log(e.style.height)) 
```
Optimised writes

```javascript
Aventador.e.menuBar.write(e => void e.style.height = '200px')); 
```

Kill a read/ write job

```javascript
Aventador.e.menuBar.kill(<ref>); 
```

Get children as an Array
```javascript
Aventador.e.menuBar.children(); 
```

Get childNodes as an Array
```javascript
Aventador.e.menuBar.childNodes(); 
```

querySelector as an Array
```javascript
Aventador.e.menuBar.query(); 
```

querySelectorAll as an Array
```javascript
Aventador.e.menuBar.queryAll(); 
```

Get siblings Array
```javascript
Aventador.e.menuBar.siblings(); 
```

Get siblings Key Entries
```javascript
Aventador.e.menuBar.siblingsKeys(); 
```

Get specific ancestor by generation
```javascript
Aventador.e.menuBar.ancestor(4); 
```

Get the nested selector for each element of an array 
```javascript
Aventador.queryEach(arrayOfElements, '.some-selector');
```

Get the nested selectors for all for each element of an array 
```javascript
Aventador.queryEachAll(arrayOfElements, '.some-selector');
```

Get the matching ancestor selector for each element of an array 
```javascript
Aventador.eachClosest(arrayOfElements, '.some-selector');
```
Assign styles by objects. 

```javascript
Aventador.e.menu.style(...sources);
```

Change the layer level of an element using a transition. 
```javascript
Aventador.e.menu.elevate(style, zIndex, callback);
```
Remaining:

```javascript 

Aventador.id() // unique Id until page refresh , postfix is optional
Aventador.id.abc(i) // creates capital letter based id prefixes via increment,  
['one','two','three'][i] // creates named postfixes  
Aventador.e.menu.data.currency // get Dataset
Aventador.e.menu.data.currency = 'gbp' // Set dataset
Aventador.e.menu.data.currency = null // remove dataset
Aventador.e.menu.dataToggle('currency') // Toggle attribute only (no value) 
Aventador.e.menu.dataCycle('currency', 'valA', 'valB', 'valC') // cycle though values 
Aventador.e.menu.getDecendants('.some-selector') // An array of decendents to a specific selector

then after a zindex change then a callback.
```