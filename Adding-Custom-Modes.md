

Here’s a version of the text with grammar fixes, improved phrasing, and added clarity:

---

# Adding Custom Modes to InkHub

InkHub allows you to add custom modes to display personalized information on your e-ink display. Follow these steps to create and integrate your custom modes:

## Steps to Add a Custom Mode

### 1. Create a Controller Class
Create a new Python file in the `services` folder. This file should define a class that extends the `Controller_template` class from `Controller_template.py`.

**Example:**

```python
# Example of a controller class
from templates import Controller_template

class MyCustomController(Controller_template):

    def __init__(self, args):
        self.response = None
        self.thread = None
        self.stop_thread = False

    def thread_function(self):
        while not self.stop_thread:
            # Code to retrieve data and update display
            # Save the data you want to show in self.response
            sleep(self.refresh)
```

---

### 2. Create a Display Class
Create a new Python file in the `displays` folder. This file should define a class that extends the `Display_template` class from `Display_template.py`.

**Example:**

```python
# Example of a display class
from templates import Display_template

class MyCustomDisplay(Display_template):

    def write_on_display(self):
        # Code to render data on the e-ink display
        print(self.data)
```

---

### 3. Update the Configuration
Add the names of your custom controller and display files to the `config.json` file in the `config` folder. Ensure that the keys match the class names in your custom files.

**Note:** The order in which you add your mode to the configuration file will determine the button it is mapped to.

**Example:**

```json
{
    "MY_CUSTOM_CONTROLLER": {
        "refresh": 0.1
    }
}
```

---

## Conclusion

By following these steps, you can easily add custom modes to your InkHub project. Customize the `write_on_display` and `thread_function` methods to display and retrieve the data you need. Happy coding!