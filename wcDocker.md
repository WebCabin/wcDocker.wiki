wcDocker API
============

The main window instance.  This manages all of the docking panels and user input. There should only be one instance of this, although it is not enforced.

****
## new wcDocker(container, options) ##
    Constructs a new docker window.

**container**  
Type: DOM Element  
The DOM element that acts as a container for the window.  This can either be in the form of a DOM element, a JQuery collection object, or a JQuery string selector.

**options**  
**Version: Beta**  
Type: Object  
An optional object that can define any options you wish to initialize the the docker with.  Supported options are:  
- **allowContextMenu**  
    Type: Boolean  
    Default: True  
    Whether to allow the built in context menu system.  

****
## registerPanelType(name, createFunc, isPrivate) ##
    Registers a new panel type, all panels must be registered before use.

    Returns true on success, false on failure.

**name**  
Type: String  
The type name, case sensitive and must be unique.  

**createFunc**  
Type: Function(panel)  
A function to be called whenever an instance of this panel type is created.  **panel** is the newly created panel object.  This function is also called using the 'new' operator and stored as a member of the panel, in the case that the function is actually a class object.

**isPrivate**  
Type: Boolean  
Default: false
An optional parameter that allows you to mark a panel type as *private*, which means it will not show up in the panel list for users to create.

****
## addPanel(typeName, location, allowGroup, parentPanel) ##
    Adds a new instance of a panel type to the window.

    Returns the newly created wcPanel object on success, false on failure.

**typeName**  
Type: String  
A string that matches a previously registered panel type, case sensitive.  

**location**  
Type: String  
An enumerated string value that determines where the new panel should be positioned.  
The following values are supported:  
wcDocker.DOCK_FLOAT = "float" = Positions as a floating window.  
wcDocker.DOCK_TOP = "top" = Positions on top of the central or parent panel.  
wcDocker.DOCK_BOTTOM = "bottom" = Positions on the bottom of the central or parent panel.  
wcDocker.DOCK_LEFT = "left" = Positions on the left of the central or parent panel.  
wcDocker.DOCK_RIGHT = "top" = Positions on the right of the central or parent panel.  

**allowGroup**  
Type: Boolean  
Whether the new panel should be combined with the parent panel or nearest panel at a given location as another tabbed item.  

**parentPanel**  
Type: wcPanel object  
An optional parameter, if supplied, the new panel will be positioned relative to this parent panel.  

****
## removePanel(panel) ##
    Removes a panel from the window.

    Returns true on success, false on failure.

**panel**  
Type: wcPanel object  
The panel object to remove.  

****
## movePanel(panel, location, allowGroup, parentPanel) ##
    Moves an already created panel to a new docking position in the window.

    Returns true on success, false on failure.

**panel**  
Type: wcPanel object  
The panel object to move.  

**location**  
Type: String  
An enumerated string value that determines where the panel should be positioned.  
The following values are supported:  
wcDocker.DOCK_FLOAT = "float" = Positions as a floating window.  
wcDocker.DOCK_TOP = "top" = Positions on top of the central or parent panel.  
wcDocker.DOCK_BOTTOM = "bottom" = Positions on the bottom of the central or parent panel.  
wcDocker.DOCK_LEFT = "left" = Positions on the left of the central or parent panel.  
wcDocker.DOCK_RIGHT = "top" = Positions on the right of the central or parent panel.  

**allowGroup**  
Type: Boolean  
Whether the panel should be combined with the parent panel or nearest panel at a given location as another tabbed item.  

**parentPanel**  
Type: wcPanel object  
An optional parameter, if supplied, the panel will be positioned relative to this parent panel.  

****
## findPanels(typeName) ##
    Searches the window for all panels of a given type.

    Returns an array of all wcPanel objects found.

**typeName**  
Type: String  
A string that matches a previously registered panel type, case sensitive.  

****
## on(eventType, handler) ##
**Version: Beta**  

    Registers the panel to receive an event.

**eventType**  
Type: String  
The event type, case sensitive. Any type name can be used and triggered manually.  

**handler**  
Type: Function(data)  
The function callback to be called whenever this event has been triggered.  'this' is the docker itself and the parameter given is the custom data object defined by the actual event being received.  

****
## off(eventType, handler) ##
**Version: Beta**  

    Unregisters an event on this panel.

**eventType**  
Type: String  
The event type to unregister, case sensitive. If the parameter is omitted, all events on the panel will be removed.  

**handler**  
Type: Function(panel, data)  
If supplied, will only remove an event that matches the given handler function.  

****
## trigger(eventName, data) ##
    Manually triggers an event on all panels.

**eventName**  
Type: String  
The name of the event to trigger.  

**data**  
Type: Object  
A custom data object to be passed in to all receiving event handlers.  

****
## basicMenu(selector, itemList, includeDefault) ##
    A simplified method for creating a basic context menu.  If you wish to use a more
    complex context menu, you can use $.contextMenu library directly.

See http://medialize.github.io/jQuery-contextMenu/docs.html for more information.

**selector**  
Type: String  
A JQuery selector string that defines which element(s) will have this context menu.  

**itemList**  
Type: Object Array  
An array of objects that define each menu item in the format {name:String, callback:Function(key,opts,panel)}.

**includeDefault**  
**Version: Beta**  
Type: Boolean  
If true, will also include all the default context menu options supplied by the panel.  

****
## bypassMenu() ##
**Version: Beta**  

    You can use this during a mouse up event to cancel any context menu
    that is about to appear.

****
## save() ##
    Saves the entire layout configuration and returns you a metadata string.

****
## restore(data) ##
    Restores a previously saved layout configuration.
    This will reconstruct all panels.

**data**  
Type: String  
A metadata string previously retrieved from the save() function.  

****
## clear() ##
    Removes all panels from the window and leaves you with the central layout only.

