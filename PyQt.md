## PyQt

PyQt refers to a **`framework`** that allows you to **`create GUI programs by connecting Python code to Qt's layout.`**  
PyQt started by making a tool that converts Qt, the Cross Platform GUI Framework of C++, into a Python module at Riverbank Computing in the UK.  
Currently, `PyQt4` version and `PyQt5` version are mainly used.

## Qt designer

Appendix: https://wikidocs.net/35479 

Qt Designer is an **`editor`** that allows you to easily edit the program layout when programming GUI using PyQt.  
There are many ways to install Qt Designer, but we will look at the easiest way to use **`Anaconda`**.

1. **Window**

`Start Menu`  

`Run ‘Anaconda Prompt’`

`Enter ‘designer’`

<img src="https://user-images.githubusercontent.com/22993697/117600632-43bb9400-b187-11eb-8333-77bb65741777.png" width="60%" height="50%">

`Qt Designer works!`

<img src="https://user-images.githubusercontent.com/22993697/117600748-841b1200-b187-11eb-86dd-c86ff57def48.png" width="60%" height="50%">

2. **Mac**

`Application`  

`Find ‘Anaconda Navigator’`

`Right-Click`

`Choose ‘Show Original’`

<img src="https://user-images.githubusercontent.com/22993697/117600754-87160280-b187-11eb-9e22-24f576be244b.png" width="60%" height="50%">

`Qt Designer works!`

<img src="https://user-images.githubusercontent.com/22993697/117600762-8a10f300-b187-11eb-9f35-5addf8ec25a3.png" width="60%" height="50%">

3. **Simple Feature Explanation**

(1) _Dialog Window_: Dialog Window is the place that will actually be the screen of the program. Widgets are placed on this screen to compose the program screen.

(2) _Widget Box_: Widget Box is a screen where widgets (objects such as buttons that function in a program) are collected. From here, you can add widgets by dragging the widgets you want to the Dialog Window. You can use various Buttons/Layouts/Display Widgets etc.

(3) _Object Inspector_: The Object Inspector is where you control the dependencies of widgets. Here, you can do things like putting widgets inside a container.

(4) _Property Editor_: Property Editor is a screen to control the properties of widgets. Also include size/font/background/title etc of widgets.

## Saving the UI and connecting it to the Python code?

Appendix: https://wikidocs.net/5226

If we have created UIs by placing widgets, we should know how to **`save this UI and connect it with Python code.`**

1. **Saving the UI**

`You can save by pressing the save button (Control + S / Command + S).`  
`The name of the UI file can be any name you like.`

> One thing to keep in mind when saving the UI file is to place it in the same directory as your Python code so that it is easy to import from your Python code.

2. **Connecting it to the Python code**

Converting UI files to Python code is more convenient to revise.

`Move ui file to a directory named C:\Anaconda3\Lib\site-packages\PyQt5\uic.`

`Select the uic directory in the C:\Anaconda3\Lib\site-packages\PyQt5 directory, hold down the Shift key and right-click. Select 'Open command window here'.`
 
<img src="https://user-images.githubusercontent.com/22993697/117600779-909f6a80-b187-11eb-8c40-2319555dce86.png" width="60%" height="50%">

`Enter ‘python -m PyQt5.uic.pyuic -x [your ui name].ui -o [your python name].py’`

<img src="https://user-images.githubusercontent.com/22993697/117600992-0c99b280-b188-11eb-8ae0-30d3a1eed550.png" width="60%" height="50%">

`If conversion is performed normally without error, [your python name].py file is created in C:\Anaconda3\Lib\site-packages\PyQt5\uic directory. You can use ui file as a python code with simply import ui file.`
