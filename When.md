When is a class that extends [Watch](Watch) to compare two items, and when the value changes and meets the requirements a user defined callback is executed.

## Example

```js
class Example extends BerryObject {
    
    awake(){
        this.watcher = this.when('a', 0).equals('b', 100, function(){
            console.log('a is equal to b');
        });
    }
    
    update(){
        this.watcher.a += 0.1;
    }
    
}
```