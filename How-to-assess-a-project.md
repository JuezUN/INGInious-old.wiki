# How to assess a project
## Introduction
Project evaluation is possible throughout the _project upload_ subproblem type. As well as _code multiple languages_ subproblem it can be added to a specific task. It manages the same parameters such as time limit, memory limit, and output limit. Additionally, the grader tab allows to create the subproblem _run file_ dynamically.

Project upload is supported for the following languages:
* **Java**
* **C/C++**
* **Python**

Do not forget to select the *multiple_languages* container to be capable to judge projects with the languages mentioned above.

## Upload a project

A *.zip* file must be submitted to assess a project and depending on the selected language there is a convention to submit a project onto the platform, these conventions are described for each language bellow:

### Java
Submissions for projects written in Java are supported for _1.7 and 1.8 JDK_ versions. To submit a Java project, the _zip_ file containing a _src_ folder and a _lib_ folder must be provided.

* **src:** this is the folder where **all** the written code must be located, this includes a _Main.java_ file which starts the program execution.

* **lib:** this is the folder where **all** the dependencies used must be located, this includes _.jar_ files and _.class_ files.

**Note:** Do not compress a folder containing the _src_ and _lib_ folders, instead it, select _src_ and _lib_ folders and compress them into a file _zip_ file. See the picture below and download the [Java example](assets/project_examples/java_example.zip) for a better understanding.

![](assets/images/How_to_asses_a_project_Java.png)



### C/C++

GCC and G++ 4.8.5 are already installed. To submit a C/C++ project, a _zip_ file must be provided. This _zip_ file must contain the source code and dependencies in the way the user likes, thus, a **Makefile** ( Go to [How to create a Makefile](https://github.com/JuezUN/INGInious/wiki/How-to-create-a-Makefile)) has to be submitted within the _zip_ file. The _makefile_ is in charge of compiling the project and execute it.

Download and see the [C++ example](assets/project_examples/cpp_example.zip) for a better understanding.

### Python

You can submit a project in either _Python 2.x or Python 3.x_. The only requirement is having a __main.py__ script which would be the entry-point for the application. You can include as many folders and sub-folders as you need. However, that the _main.py_ script must be put in the root of the compressed file.

[Python2 zip example](assets/project_examples/Python2.zip)

[Python3 zip example](assets/project_examples/Python3.zip)

Remember that the _zip_ file must contain directly the _main.py_ file. That is to say that you have to be careful when you are compressing the folder. Be sure to compress the **files inside the folder** so that when INGInious decompress the file the file it has access to the elements without going trough intermediate folders.

##### Compare

![](assets/images/How_to_assess_a_projecto_python.png)

_Incorrect.zip_ (Left image) was compressed from outside while _Python2.zip_ (Right image and the correct one) was compressed from inside the project folder. In other words, **once the project is decompressed, we should have a file structure as if we were inside you project folder (not outside).**



