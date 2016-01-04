#SpecRunner
A Simple NSpec Runner for windows

##What the tool Do?
SpecRunner is a windows application which is capable of loading the file containing the NSpecs and running them when the user wants. Some of the important features are:
* Loading and running multiple assemblies at once
* Saving the loaded as assemblies so that they can be opened again 
* Running group of or individual specs with detail information
* Representing stack trace for all the failed cases
* Debugging the NSpecs by attaching the process to Visual Studio

##Requirements
* In order to run the application you need to meet the following requirements:
* .Net Framework 4.5
* Visual Studio for debugging
* Windows 7 or later
* And an assembly containing assemblies

Running the application is quite simple, just double click on SpecRunner.exe. You will be greeted with a simple interface

![The-Application](https://cloud.githubusercontent.com/assets/3350636/12087278/cd538964-b2f7-11e5-92f7-ddb62d403ae9.png)

There is nothing much to do here without the spec files. We can add an assembly by clicking on the File > Add Assembly menu option.
![menu](https://cloud.githubusercontent.com/assets/3350636/12087277/cd53133a-b2f7-11e5-8ac6-3194212fe2aa.png)

Once done the application populates all the available NSpecs. Apart from this you can also save the project which contains you set of assemblies. This is very useful features when you have multiple test assemblies and you want to run all the specs altogether.

The application is capable of loading multiple NSpec assemblies at once and running them together. I will leave it to you to dig this deeper. Once the NSpecs are loaded, we can easily browse on any of the available test classes.
![specs](https://cloud.githubusercontent.com/assets/3350636/12087281/cd56717e-b2f7-11e5-8a63-9cc827470262.png)

For running the NSpecs, select the Assembly file name or the spec you wish to run. If you have multiple assemblies then in that case you need to select the topmost element **“Assemblies”**. 
![running-sepcs](https://cloud.githubusercontent.com/assets/3350636/12087279/cd54108c-b2f7-11e5-961b-f8ea23eae46d.png)

As you can see, the application displays the Total specs executed and the failed count. Apart from showing this information, it also shows the list of errors. The **Green** icon represents those Specs which were successfully executed and the **Red** ones are those which failed.


At the lower right portion of the application window, the errors are shown. Clicking on any error shows its stack trace. 
![errors](https://cloud.githubusercontent.com/assets/3350636/12087280/cd54358a-b2f7-11e5-8be5-fcf331416b76.png)

##What to look forward?
I am planning to add few more features like filtering the tests by Tags. Another useful feature can be adding code coverage (yes it is possible). Hope it will be useful enough to everyone else just like me.

##References
* [http://nspec.org/](http://nspec.org/)
* [https://github.com/mattflo/NSpec](https://github.com/mattflo/NSpec)

