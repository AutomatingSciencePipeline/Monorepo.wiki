# Running an Experiment

This section covers how to, as a user of the Automating Science Project system, with an instance of the system already running, run an experiment and view its output.

Definitions:
* Trial: A run of submitted code with a config file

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
This should bring up the Experiment Information page.

![informationStep](https://user-images.githubusercontent.com/23245825/223880912-8f234bb7-0958-4a04-ad18-81bd33d3b9cc.png)

Field Specifications
* If your project creates an extra file as its result specify the name and extension of the file in the Extra Trial File textbox so that the system knows how to find it. (This can be the same as Trial Result)
* If your project creates a two line csv file to store the output of the trial specify the name and extension of the csv file in the Trial Result textbox. (This can be the same as Extra Trial File)
* If you want to store any system prints from a trial keep the Keep Logs checkbox checked, otherwise uncheck it.

Here's an example of a filled out information page
![filledInformationPage](https://user-images.githubusercontent.com/23245825/223881669-9d3790fa-115b-498b-9751-346b6047820f.png)

Clicking next will bring you to the parameter input page

![parameterPage](https://user-images.githubusercontent.com/23245825/223881744-33f91bb3-0eb1-44dd-bff2-4bb2964be5a1.png)
There are 4 supported parameter types; Integers, Floats, Strings, and Booleans. Strings and booleans are treated as constants and are not iterated upon.
* Integers and floats have 4 fields, default, min, max, and step. default is the default value the variable will have when not being iterated. min, max, and step determine how the variable will be iterated.

To add a parameter to the experiment click on the box that contains the desired type of parameter. This will add a form item that you can enter more information into like so.

![emptyParams](https://user-images.githubusercontent.com/23245825/223882117-d28d2a96-c3af-425b-97cb-16005c3b7a42.png)
You can then enter in the required information.

Here's an example of a filled parameter page
![image](https://user-images.githubusercontent.com/23245825/223882365-97057fe0-9e48-49ec-bcd4-8ddc88661b02.png)

Once you have entered your parameter information, clicking next will bring you to the user defined constants page.
![constsPage]https://user-images.githubusercontent.com/23245825/223882904-ae4646b3-bcd8-417a-9f74-143c67092bea.png)
On this page you can define the values for the variables that do not need to be iterated upon. You must input information into the text area like it is a .ini or .config file like so
```ini
[const]
a = -1
;test comment
b = 10.5
invert = False
[Strings]
c = Test String```




Once you have your desired parameters, click the next button to pull up the confirmation page. Clicking next again will bring up a page that contains a 
dropzone, when you are ready to run your experiment drag your experiment file into the dropzone and click dispatch.

Afterwards a new item will appear on the home page. once the experiment is concluded a button to download the results of the experiment will appear along with the amount of successes and failures.
If you specified a File Output there will also be a separate button to download a zip of each file output from the experiment runs

## Known bugs

* the home page can occasionally be finnicky with updating when new experiments are ran, a refresh of the page should fix that
