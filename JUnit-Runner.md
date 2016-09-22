In this lab, we will create BDD scenarios and a JUnit runner to test a simple calculator class, ``CalculatorHandler``. The ``CalculatorHandler`` is a simple calculator that takes two operands and performs simple math functions on them. Traditionally, BDD scenarios will be written first to define the application functionality. For the sake of simplicity, we will write the scenarios and glue code to compliment an application class.

If you look in the pom.xml, you'll see that we have two test dependencies for Cucumber. One is the core api, and the other is for setting up Cucumber JUnit runners. 

Open the class ``CalaculatorScenarioRunnerTest``. This will be our JUnit runner for Cucumber. First, we need to specify to use Cucumber with the JUnit @RunsWith annotation on the class:

``@RunWith(Cucumber.class)``

Now we will provide some Cucumber specific details for the runner with @CucumberOptions on the class.

``@CucumberOptions(features = "src/test/resources/features", glue = "org.example.calculator.cucumber.steps", strict = true)``

You can see here that we are specifying a file location for the feature files, a package location for glue code to reside, and a strict option. The strict option enforces that the cucumber scenario will fail as soon as it comes across a step that is not implemented.

Now that we have our runner, go ahead and run it as a JUnit test. You will see in the console output something similar to the following, telling you that no feature files were found:

```
No features found at [src/test/resources/features]

0 Scenarios
0 Steps
0m0.000s
```