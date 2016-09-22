Now that we have a scenario written, let's start writing glue code. Go ahead and run the ``CalculatorScenarioRunnerTest`` as a JUnit test. You will notice that the test has failed since we don't have the glue code written yet. Also take note that JUnit organizes the by feature file, scenario, all the way down to each individual step. This can be very useful for determining where a scenario has failed.

Open up the CalculatorSteps class. This is where we will define our glue code for scenario steps. For this lab, we will be using lambda expressions to write our glue code. Prior to Java 8, you had to annotate methods for glue code, which is verbose. If you want to look at the annotation based syntax, follow this [link](https://cucumber.io/docs/reference/jvm#annotated-methods-java-6-and-onwards).

First we'll need to implement the cucumber interface ``cucumber.api.java8.En`` so that we can define lambda expressions with the English reserved keywords. There are interfaces for other languages 

Open up the console in Eclipse to get the output from the test failure. You can rerun the runner class to reproduce the output.