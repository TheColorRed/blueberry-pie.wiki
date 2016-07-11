Watch is a class that extends [Watch](Watch) allows other classes can build off of to create custom unique watchers to watch objects.

#### changed(watch, callback)

When the watched item changes, the callback will be executed. The callback will receive the following parameters:

* oldVal the value before the change
* newVal the value after the change

#### destroyed(watch, callback)

When a parameter gets destroyed, the callback will be executed.

## Example

```js
class Example extends BerryObject {
    
    awake() {
        this.watcher = watch()
            .change('a', function (oldVal, newVal) {
                console.log(`${oldVal} -> ${newVal}`);
            })
            .destroyed('a', function(){
                console.log('"a" was destroyed');
            })
            .listen();
    }

    start() {
        var self = this;
        setInterval(function () {
            self.watcher.a += 1;
        }, 1000);
    }
    
}
```