## Software requirements
* [Python](https://www.python.org/downloads/)
* [Robotframework](http://robotframework.org/)
* [Google Chrome Driver](https://chromedriver.storage.googleapis.com/index.html)
* [Jenkins](https://jenkins.io/)
* [Selenium Grid](https://www.seleniumhq.org/projects/grid/)
* Text Editors
  * [VS Code](https://code.visualstudio.com/)
  * [Atom](https://ide.atom.io/)
  * [Sublime Text](https://www.sublimetext.com/)

## Installation

**Step 1 :: Install Python**
Check in command line (cmd/terminal)
```
$python -V
Python <python version>
```

**Step 2 :: Install [pip](https://pypi.org/project/pip/) or Package Installer for Python**
Check in command line (cmd/terminal)
```
$easy_install pip
$pip -V
pip <python version>
```

### When you got problem 
> command not found or
> pip/python not recognized

Solution :: set in environment variable

For Windows 
```
$set PYTHON_HOME=<absolute path of your python installed path/directory>
$set PATH=.;%PYTHON_HOME%;%PYTHON_HOME%\scripts;%PATH%
```
For Mac and Linux
```
$export PYTHON_HOME=<absolute path of your python installed path/directory>
$export PATH=.:$PYTHON_HOME:$PYTHON_HOME\scripts:$PATH
```

**step 3 :: Install Robotframework**
```
$pip install robotframework
$robot

[ ERROR ] Expected at least 1 argument, got 0.

Try --help for usage information.
```

**step 4 :: Install Robotframework libraries**
```
$pip install robotframework-seleniumlibrary
```

Let's Go !!
 
