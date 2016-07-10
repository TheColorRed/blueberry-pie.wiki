When is a utility that can watch items for changes during script execution. When values meet the requirements a user defined callback is executed.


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