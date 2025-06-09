## Getter

### GetMenuContainer
* Gets the objectreference of the currently opened container in container menu
```papyrus
ObjectReference Function GetMenuContainer() global native
```
### IsShowingMenus
* Returns whether menus are visible (eg. check if menus are hidden using `tm` console command)
```papyrus
Bool Function IsShowingMenus() global native
```
## Setter
### ShowBookMenu
```papyrus
Function ShowBookMenu(Book akBook) global native
```
### ShowMenu
```papyrus
Function ShowMenu(String asMenuName) global native
```
### HideMenu
```papyrus
Function HideMenu(String asMenuName) global native
```
### ToggleOpenSleepWaitMenu
* Display or hide `Sleep/Wait` menu
```papyrus
Function ToggleOpenSleepWaitMenu(bool abOpenSleepMenu) global native
```