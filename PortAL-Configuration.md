## The PortAL configuration file

The configuration file is a XML file named **portal.xml**.
Portal automatically reload the configuration when the XML file is modified.
By default PortAL will load the file in the same folder than the binary ; but you can create your personal configuration file
```
%localappdata%\GUIPro\portal.xml
```

On recent Windows Operating Systems, you need administrator rights to edit a file in the `Program Files` folder. Using a configuration in your local application data folder will be easier for you to edit and if you have administrator rights, you can customize the default configuration file for every user in the computer.

### Portal main element

The configuration is a simple XML file but it has to follow some rules.
```XML
<?xml version="1.0" encoding="UTF-8"?>
<portal>
  <!-- Your configuration here -->
</portal>
```
The file must contain a `portal` root element (and only one).

This root element have two possible parameters.
```XML
<portal defaultshell="false" showshortcut="true">
```
* **defaultshell** indicates if you want to launch by default the applications using the windows shell or if you let PortAL execute the application.
  The windows shell has the possibility to open documents. If the "application" is a HTML file, it will open your default browser to open the page.
* **showshortcut** indicates if you want to display (by default) the application shortcut in the PortAL menu.

The elements you will place directly in the `portal` root will be displayed in the system tray (systray).
* If you place a `group`, PortAL will display a menu when you will click on the systray icon.
* If you place an `app`, PortAL will launch directly the application when you will click on the systray icon.

### Group

### Application

### Separator

### Special tags

## Hotkeys

### Keys

### Modifiers

### Override

## Variables replacement

## Icons