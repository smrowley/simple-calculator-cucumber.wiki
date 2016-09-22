Now that we have a scenario written, let's start writing glue code. Go ahead and run the ``CalculatorScenarioRunnerTest`` as a JUnit test. You will notice that the test has failed since we don't have the glue code written yet. Also take note that JUnit organizes the by feature file, scenario, all the way down to each individual step. This can be very useful for determining where a scenario has failed.

Open up the CalculatorSteps class. This is where we will define our glue code for scenario steps.

Open up the console in Eclipse to get the output from the test failure. You can rerun the runner class to reproduce the output.