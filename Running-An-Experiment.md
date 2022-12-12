# Running an Experiment

This section covers how to, as a user of the Automating Science Project system, with an instance of the system already running, run an experiment and view its output.

If you need a local copy the system, view the [User guide](./User-Guide).

## Prepare your Code

> Winter 2022: Currently, the system only accepts single file python projects or Java .jar applications that have a single return value or output to a CSV file.

### Python
A sample script for Python can be found [in the repository](https://github.com/AutomatingSciencePipeline/Monorepo/blob/main/scripts/proof_of_concept/addNumsforConfig.py).

Before running submitting an experiment to the system modify your code so that it accepts the location of a .ini config file as a command line argument to get access to experiment parameters, also have your file print out the return value to the command line.

A guide for using .ini config files can be found here: <https://docs.google.com/document/d/1kTmFn61QkkfWvBuImnBgnrRV0LtZva7u6gRnt_BK9zY/edit> (TODO migrate to wiki page)

Set up your code such that it will accept a .ini config file in the form of

```ini
[DEFAULT]
g = 5
p = 50
gl = 1
mr = 0.2
s = 1
```
### Java
A sample script for Java can be found [in the repository](https://github.com/AutomatingSciencePipeline/Monorepo/blob/main/scripts/proof_of_concept/AddNumsJavaFiles).

Similarly to Python configure your Java project to accept the location of a properties config file as a command line argument to get access to experiment parameters, also have your file print out the return value to the command line. 

Set up your code such that it will accept a .properties config file in the form of

```properties
g = 5
p = 50
gl = 1
mr = 0.2
s = 1
```

After editing your Java project, export it into a .jar file. A good guide on how to do so in IntelliJ can be found [here](https://www.jetbrains.com/help/idea/compiling-applications.html)

## Uploading to the System

When First logged in this should be what you see.
![landing page](https://user-images.githubusercontent.com/23245825/201237091-42cd26fa-8649-4ecb-9386-bbabc3a85a01.PNG)

To start an experiment click the blue 'new experiment' button on the top left corner on the page.
This should bring up the parameter editing page.

![parampage](https://user-images.githubusercontent.com/23245825/207173048-94b05c8c-9f7e-4392-a31b-bcef1f8877d6.png)

If your project outputs a file as it's result specify the name of the file in the File Output textbox so that the system knows how to find it
The system currently supports 4 types of parameters: Integers, Floats, Booleans, and String.
String values are treated as constants, and are not iterated on.

To add a parameter to the experiment click on the box that contains the type of parameter. This will add a form item that you can enter more information into like so.

![EmptyParams](https://user-images.githubusercontent.com/23245825/207173344-4cace7e6-58f0-4c1f-9291-febfea75a4f1.png)
You can then enter in the required information.
Once you have your desired parameters, click the next button to pull up the confirmation page. Clicking next again will bring up a page that contains a dropzone, when you are ready to run your experiment drag your experiment file into the dropzone and click dispatch.

Afterwards a new item will appear on the home page. once the experiment is concluded a button to download the results of the experiment will appear along with the amount of successes and failures.
If you specified a File Output there will also be a separate button to download a zip of each file output from the experiment runs

## Known bugs

* the home page can occasionally be finnicky with updating when new experiments are ran, a refresh of the page should fix that
