Now that we have a scenario written, let's start writing glue code. Go ahead and run the ``CalculatorScenarioRunnerTest`` as a JUnit test. You will notice that the test has failed since we don't have the glue code written yet. Also take note that JUnit organizes the by feature file, scenario, all the way down to each individual step. This can be very useful for determining where a scenario has failed.

#### Setup Step Class

Open up the CalculatorSteps class. This is where we will define our glue code for scenario steps. For this lab, we will be using lambda expressions to write our glue code. Prior to Java 8, you had to annotate methods for glue code, which is verbose. If you want to look at the annotation based syntax, follow this [link](https://cucumber.io/docs/reference/jvm#annotated-methods-java-6-and-onwards).

First we'll need to implement the cucumber interface ``cucumber.api.java8.En`` so that we can define lambda expressions with the English reserved keywords. There are interfaces for other languages as well. Now we need to explicitly define a default constructor for the step class.

```
public CalculatorSteps() {

}
```

Open up the console in Eclipse to get the output from the test failure. You can rerun the runner class to reproduce the output. You will see that cucumber conveniently produces glue code templates for all the steps you haven't implemented. Copy these into the constructor of the CucumberSteps class.

Notice that the first parameter of the step definition is a regular expression. Group expressions are retrieved in sequence through the parameters of the lambda. In our case, we only have one group expression for the operand value, hence one Integer parameter. Typically, cucumber is smart enough to predetermine which datatype you intend to use with your scenarios, but it is up to the developer to ensure that the correct types are used. It is also a good idea to rename the parameters to be more descriptive.

#### Staging The Test Data

We need a way to keep track of our operand values and result, so let's define them in our step class. We'll also define a member for our CalculatorHandler, which will be invoked.

```
private CalculatorHandler calculatorHandler;

private Integer operand1;
private Integer operand2;
private Integer result;
```

Now update the Given step lambdas to set the operand fields accordingly.

```
Given("^the first operand is (\\d+)$", (Integer operand1) -> {
	this.operand1 = operand1;
});

Given("^the second operand is (\\d+)$", (Integer operand2) -> {
	this.operand2 = operand2;
});
```

#### Executing Our Process

In our When step, we need to execute our calculator to do the addition of the two operands. Replace the contents of the When lambda with the following:

```
When("^I do an addition calculation$", () -> {
	result = calculatorHandler.doOperation(operand1, operand2, Operator.ADDITION);
});
```

You are allowed to have multiple When steps in a scenario in order to execute a sequence of functions.

#### Assertions

Now we have to define the Then step. This is where your assertions go, and they work like a typical JUnit assertion. Since we set the result field from the When step, all we have to do is assert that it equals the value we specify from our scenario. Go ahead and add the following import for JUnit assertion:

```
import static org.junit.Assert.assertEquals;
```

Then add the following line to the Then step definition we had generated:

```
Then("^the result should be (\\d+)$", (Integer expectedResult) -> {
	assertEquals(expectedResult, result);
});
```

Go ahead and run the the runner with JUnit, and you will notice it fails on the When step with a NullPointerException because of calculatorHandler being null.

#### Lifecycle Hooks

We need a way to instantiate the test class before the scenario is executed. We can do this with a test hook for the before stage with the following:

```
Before(() -> {
	calculatorHandler = new CalculatorHandler();
});
```

Let's also add a test hook for after scenario completion to nullify the test data and prevent data from leaking to any other scenarios that may be run:

```
After(() -> {
	calculatorHandler = null;
	operand1 = null;
	operand2 = null;
	result = null;
});
```

Go ahead and rerun the JUnit runner, and you should see the scenario passing.