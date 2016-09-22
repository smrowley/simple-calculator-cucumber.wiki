In this lab, we will create BDD scenarios and a JUnit runner to test a simple calculator class, ``CalculatorHandler``. The ``CalculatorHandler`` is a simple calculator that takes two operands and performs simple math functions on them. Traditionally, BDD scenarios will be written first to define the application functionality. For the sake of simplicity, we will write the scenarios and glue code to compliment an application class.

If you look in the pom.xml, you'll see that we have two test dependencies for Cucumber. One is the core api, and the other is for setting up Cucumber JUnit runners. 

Open the class ``CalaculatorScenarioRunnerTest``. This will be our JUnit runner for Cucumber. First, we need to specify to use Cucumber with the JUnit @RunsWith annotation:

``@RunWith(Cucumber.class)``