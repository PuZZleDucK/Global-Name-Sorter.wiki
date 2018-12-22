# Global Name Sorter Wiki
![](https://puzzleduck.github.io/Global-Name-Sorter/icon.svg)

There are three major projects in the solution provided. The `NameSorter` library provides all the processing and formatting capabilities seperated into modules, The `GlobalNameSorter` application is a command line application for interaction with the NameSorter library and delegates most of the processing onto the library. The final project is the `NameSorter.Tests` project which contains extensive unit testing of the NameSorter library, integration testing of the GlobalNameSorter application and stress testing of the application.


## Contributing workflow

This project has been using the following workflow:

- Create a new feature branch: `git branch feature-branch-name`
- Create failing test cases and commit: `git commit -m "Testing: test the shiny new feature"`
- Code to pass the test and commit the solution: `git commit -m "Feature: my new feature"`
- Push your code to GitLab: `git push origin feature-branch-name`
- and Initiate a pull request


## Running the project

To get started, clone the project and change into the directory
```
git clone
cd
```

To build a developmet version simply run:
```
dotnet build
```

Then to run the command line interface demo run:
```
dotnet run --project GlobalNameSorter
dotnet run --project GlobalNameSorter NameSorter.Tests/Examples/04-provided-example.txt
```

To run the project tests:
```
dotnet test
```


## Things to do

Add example test files:
- [ ] edit `NameSorter.Tests/IntegrationTests.cs` and add an inline data entry to the "ProgramWritesExpectedOutputToFile" theory for your file.
- [ ] add an input `.txt` file and an `-expected-result.txt` output file to `NameSorter.Tests/Examples`
- [ ] runt dotnet test and verify your example is running
- [ ] submit a pull request :D


## Finding out more

You can check out our [contributing documentation](https://github.com/PuZZleDucK/Global-Name-Sorter/blob/master/CONTRIBUTING.md) or the [Global Name Sort webpage](https://puzzleduck.github.io/Global-Name-Sorter/) to find out more about the project.