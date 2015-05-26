This file is a list of reassigning and explanation of what the various events do.

```C#
public abstract void Update(GameTime gameTime);
```

Needed for the SI input. Not needed for the Windows input. I will probably remove this from here and only implement it in the subclasses as needed. 

###Keyboard Events

######Character Entry

```C#
public abstract event EventHandler<KeyboardEventArgs> KeyTyped;
```

Event fired when a character is entered. Should repeat if the key is held. For SI this is the `SIKeyboardEvents.RepeatDelay` property. For windows the OS's settings are used. 

######State Change

```C#
public abstract event EventHandler<KeyboardEventArgs> KeyDown;
```

```C#
public abstract event EventHandler<KeyboardEventArgs> KeyUp;
```

Both of these are basic state change notifications. 

###Mouse Events

######Movement

```C#
public abstract event EventHandler<MouseEventArgs> MouseMoved;
```

Fired when the mouse is moved.

```C#
public abstract event EventHandler<MouseEventArgs> MouseDragged;
```

Fired when the mouse is moved and a button is held down.

######Button State Change

```C#
public abstract event EventHandler<MouseEventArgs> MouseClick;
```

This will probably be removed. Currently SI handles it by keeping track of down/up combos within a specific distance and time. It is not part of the windows message queue though and the time/distance tracking is an abstraction I don't think is useful to provide.

```C#
public abstract event EventHandler<MouseEventArgs> MouseDoubleClick;
```

Triggered if a down/up/down/up combo is triggered within a certain time. For SI this is set using the MouseEvents.DoubleClickMaxMove and MouseEvents.DoubleClickTime properties. For the windows message queue it just seems to be time related to I'll probably move the distance requirement from SI after I confirm that. 

```C#
public abstract event EventHandler<MouseEventArgs> MouseDown;
```

Basic state changes.

```C#
public abstract event EventHandler<MouseEventArgs> MouseUp;
```

Basic state changes.

######Wheel State Change

```C#
public abstract event EventHandler<MouseEventArgs> MouseWheel;
```

Basic state change. Keeps track of the total amount of mouse change. Probably should be a way to reset this value.