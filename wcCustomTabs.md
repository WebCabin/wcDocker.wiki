wcCustomTabs API
================
**Version: Trunk**  

This is a tabbed document designed to follow the style of docker and its current theme system, for use inside a panel layout.  Each tab is accompanied by its own tab content area that is a wcLayout.  It supports tab re-ordering and removal, but does not allow the tab to be dragged and docked elsewhere.

****
## new wcCustomTabs(container, parent) ##
    The constructor to create the tabbed area.  The container element given
    determines the size and placement of the entire tabbed area including
    individual tabs as well as their content areas.

**container**  
Type: DOM Element or JQuery selector  
The container element for the tabbed document.  

**parent**  
Type: wcPanel object  
The panel that contains this layout.  

****
## docker() ##
    A convenience function that retrieves the owning docker instance.

****
## update() ##
    Updates the tab positioning and any buttons.

****
## destroy() ##  
    Destroys the tab document and all content layouts.

****
## addTab(name, index) ##
    Adds, or Inserts a new tab (with its own wcLayout area) into the
    tabbed document.  Returns the wcLayout of the newly added tab.  

**name**  
Type: String  
The name to display and identify the tab.  

**index**  
Type: Integer  
The index to insert the tab.  If omitted, the tab will be appended to the end.  

****
## removeTab(index) ##
    Removes a tab at a given index. Returns true if the tab was removed.  

**index**  
Type: Integer  
The index of the tab to remove.  

****
## tab(index, autoFocus) ##
    Selects a tab.  

**index**  
Type: Integer  
The index of the tab to select.  

**autoFocus**  
Type: Boolean  
If true, the tab will automatically scroll into view on the title bar if it is not currently visible.  

****
## layout(index) ##
    Retrieves the wcLayout at a given tab position.  

**index**  
Type: Integer  
The index of the tab to retrieve.  

****
## moveTab(fromIndex, toIndex) ##
    Swaps the position of a tab from one position to another.  

**fromIndex**  
Type: Integer  
The index of the tab being moved.  

**toIndex**  
Type: Integer  
The index of the tab to swap with.  

****
## closeable(index, closeable) ##
    Gets, or Sets whether a given tab area can be closed by the user.
    By default, tabs are not close-able.

**index**  
Type: Integer  
The index of the tab to alter.  

**closeable**  
Type: Boolean  
If supplied, assigns whether the tab is close-able.  

****
## scrollable(index, x, y) ##
    Gets. or Sets whether a given tab area will show scroll bars if
    its contents does not fit.  By default, tabs are scroll-able on
    both axis.
    
**index**  
Type: Integer  
The index of the tab to alter.  

**x, y**  
Type: Boolean  
If supplied, assigns whether the tab is scroll-able on that axis.  

****
## overflowVisible(index, visible) ##  
    Gets, or Sets whether a given tab area allows child elements to
    be visible outside of its content area (e.g. popup menu).

**index**  
Type: Integer  
The index of the tab to alter.  

**visible**  
Type: Boolean  
If supplied, assigns whether overflow is enabled on this tab.  

****
## 