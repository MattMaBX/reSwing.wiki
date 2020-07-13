# **reSwing project documentation**-2020.7.13

## 1. Project Introduction
The design inspiration for this project comes from the [EasyGUI](https://easygui.readthedocs.io/en/master/?hmsr=aladdin1e5) module in the Python language, which can generate a GUI interface with a simple one-line statement. If you need to use a simple graphical interface to complete the interaction in the Java language, you need a lot of code. The purpose of reSwing is to realize the generation of a simple graphical interface using simple 1-2 lines of code in Java.

## 2. Function description and usage

### 1. MsgBox class

The MsgBox class is used to generate a simple message popup and a button, **does not return any value**. There is only one constructor in the class. After calling the constructor, initialize and display the window directly. **Parameter determines whether to block the thread (not blocked by default)**. Constructor parameters include:
-String massage: The text content displayed in the pop-up window (cannot be omitted unless no parameters are passed in).
-String title: window title (the default value is MsgBox when omitted).
-String button_text: Button text (the default value is Get if omitted).
-boolean wait: Whether to block the thread (the default value is false if omitted).

You can call the constructor MsgBox() with no parameters to initialize a sample window.

### 2. BoolBox class

The BoolBox class is used to generate a window with a message prompt and two buttons. When the first button is selected **returns boolean true**, when the second button is selected or the user closes the window **returns boollean false** . Use the constructor to initialize the object, **display the window and block the thread when calling the getResult() method**. Constructor parameters include:
- String massage: The text content displayed in the pop-up window (cannot be omitted unless no parameters are passed in).
- String title: window title (the default value is BoolBox when omitted).
- String yes_text: Confirm button text (can only be omitted at the same time as no_text, the default value is Yes after being omitted), and returns boolean true after clicking.
- String no_text: Cancel button text (can only be omitted at the same time as yes_text, the default value is No after being omitted), and boolean false is returned after clicking.

You can call the BoolBox() constructor without parameters to initialize a sample object and call the getResult() method on it to display the sample window.

### 3. TextBox class

The TextBox class is used to generate a window with one or more text boxes. Use the construction method to initialize the object, **display the window and block the thread when calling the getResult() method, and the return value is a Stirng[] array composed of each user input** until the user clicks the confirm button or closes the window. Constructor parameters include:
- String[] label: String array composed of text box titles. The number of text boxes in the generated window is the same as the number of titles in the array and the order is the same. The order of the elements in the final returned array is the same as the array (this parameter cannot be omitted unless no parameters are passed in).
- String title: window title (default value is TextBox after omitting).

You can call the TextBox() constructor without parameters to initialize a sample object and call the getResult() method on it to display the sample window.

### 4. PasswordBox class

The PasswordBox class is used to generate a login interface where the user name is displayed in plain text and the password is displayed in cipher text. Use the constructor to initialize the object, **Display the window and block the thread when the getResult() method is called, until the user clicks the confirm button or closes the window. The return value is a String[] array containing only two elements**, the first element is the username entered by the user, and the second element is the password entered by the user. Constructor parameters include:
- String text_label: clear text box label (can only be omitted at the same time as password_label, the default value is User Name after being omitted).
-  String password_label: cipher text label (can only be omitted at the same time as text_label, the default value is Password after being omitted).
- String title: window title (the default value is PasswordBox after being omitted).

You can call the construction method PasswordBox() without parameters to initialize a sample object and call the getResult() method on it to display the sample window.

### 5. ChoiceBox class
The ChoiceBox class is used to generate an interface with a drop-down menu for the user to choose, initialize the object using the constructor, **display the window and block the thread when the getResult() method is called, until the user clicks the confirm button or closes the window, and returns to the selected Items (string). **Construction method parameters include:
- String label: the label of the drop-down menu (cannot be omitted unless no parameters are passed in).
- String[] items: All options in the drop-down menu (cannot be omitted unless no parameters are passed in).
- String title: window title (the default value is ChoiceBox after being omitted).

You can call the ChoiceBox() constructor without parameters to initialize a sample object and call the getResult() method on it to display the sample window.

### 6. ButtonBox class
The ButtonBox class is used to generate a window containing prompt information and multiple buttons. The constructor is used to initialize the object. **When calling the getResult() method, the window is displayed and the thread is blocked until the user clicks the button or closes the window, and returns to the selected Item (String). **Construction method parameters include:
- String massage: prompt message text (cannot be omitted unless no parameters are passed in).
- String[] text: The text of all buttons (cannot be omitted unless no parameters are passed in).
- String title: Window title (the default value is ButtonBox when omitted).

You can call the ButtonBox() constructor without parameters to initialize a sample object and call the getResult() method on it to display the sample window.

### 7. DisplayBox class
The DisplayBox class is similar to MsgBox, but it can display a larger amount of text, has the feature of word wrap, and does not return any value**. There is only one constructor in the class. After calling the constructor, initialize and display the window directly. **Parameter determines whether to block the thread (not blocked by default)**. Constructor parameters include:
- String source: The text content displayed in the window (cannot be omitted unless no parameters are passed in).
- String title: window title (the default value is MsgBox when omitted).
- int rows: the number of rows in the display area (can only be omitted with columns, the default value is 10 after being omitted).
- int columns: the number of columns in the display area (can only be omitted with rows, the default value is 30 after being omitted).
- boolean wait: Whether to block the thread (the default value is false if omitted).

You can call the DisplayBox() constructor without parameters to initialize a sample window.

### 8. FileDisplayBox class (extends DisplayBox)
The FileDisplayBox class inherits from the DisplayBox class, the only difference is that the source of the displayed text becomes a local file, not a String variable. There is only one constructor in the class. After calling the constructor, initialize and display the window directly. **Parameter determines whether to block the thread (not blocked by default)**. Constructor parameters include:
- String source: The file name used for display (**includes the file extension**. This parameter cannot be omitted unless no parameters are passed in).
- String title: window title (the default value is MsgBox when omitted).
- int rows: the number of rows in the display area (can only be omitted with columns, the default value is 10 after being omitted).
- int columns: the number of columns in the display area (can only be omitted with rows, the default value is 30 after being omitted).
- boolean wait: Whether to block the thread (the default value is false if omitted).

You can call the FileDisplayBox() constructor without parameters to initialize a sample window.