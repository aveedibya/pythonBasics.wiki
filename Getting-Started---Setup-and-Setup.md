## **Welcome to Python Basics getting started guide.**

First things first! Get Python and an editor installed and set up. Technically, you can use any editor and install python in any way you like. But, I have listed some steps I personally find convenient.

### **_Step 1: Install Python_**

The one that I have used the most is [Anaconda Python Distribution](https://www.anaconda.com/distribution/). Anaconda comes with a text editor called Spyder. I find it very convenient to use, and you can write Python scripts, and test those scripts in one window. Anaconda distribution is completely free to download and use.

### **_Step 2: Python CLI Execution_**

To host Python applications on your computer before pushing to cloud, we need to ensure you can execute Python scripts from the command-line interface (CLI). This is easy and most of the time already set up in Mac, but not so much in Windows OS. If you have Windows OS, then follow these steps:

1. Click the windows icon in bottom left and type cmd.
2. Click cmd application under Programs. This opens command-prompt in windows (equivalent to Terminal in Mac OS).
3. Type `python` and press Enter.
4. You should see an error message. If not, then python is already set up for CLI execution, you can skip the teps below. Else, continue the steps.
5. Find the python.exe file in Anaconda folder. Usually, this is located in C:/Users/<username>/Programs/Anaconda. 
6. Then click the windows icon and type `env`. Select the option "Edit the system environment variables".
7. Click Environment Variables from the pop up window.
8. Under System Variables, click New. In the variable name, type `PATH` and in variable value, type the full path of the python.exe file location from step 5. Click OK, Click OK.
9. Go back to step 3 and step 4. You should not see any error message in step 4 now.

### **_Optional Steps:_**

An alternate free editor is [Atom (made by Github)](https://atom.io/). Atom, in general is a great editor and works with multiple languages, not just Python. You can use it to edit Python, R, SQL, HTML, CSS, Javascript, Ruby, etc.