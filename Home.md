## Aventador.read(<callback>)
 Synchronous scheduled DOM reads.

### Aventador.write(<callback>)
 Synchronous scheduled DOM writes.

### Aventador.kill(<job-ref>)
 Kills a scheduled job. 


### Aventador.register.menuBar = document.querySelector('.menubar');
Register an element.

Get Element 
### Aventador.e.menuBar();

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
