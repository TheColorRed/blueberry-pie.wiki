### Messages

#### awake

Fired when an object gets created. At this point, it should be assumed that no other objects have been created yet. This event is only fired one time on each component.

#### onEnable

Fired when an object gets enabled, either once the object is loaded, or is no longer disabled.

#### onDisable

Fired when an object goes from an enabled state to a disabled state.

#### onDestroy

Fired when an object gets destroyed.

#### start

Fired when an object is created. At this point we can assume that all objects are known to Blueberry. This event is only fired one time on each component.

#### update

Fired on every frame, by default Blueberry will try to hit 240 fps.

#### lateUpdate

Fired on every frame after all the object's components have run update.

#### click

Fired when a berry object is clicked.

#### onEnterViewport

Fired when a berry object has entered the viewport.

#### onExitViewport

Fired when a berry object has completely left the viewport.