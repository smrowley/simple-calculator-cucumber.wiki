#### Scenario Outlines

There are going to be many cases where you want to test the same scenario with different parameters. This is where a scenario outline comes into play. The syntax is mostly the same, with a few key changes. First, when defining the scenario name, we use ``Scenario Outline:`` instead of ``Scenario:``. We also define parameters with angle brackets that will be replaced when the scenario is executed.

Let's go ahead and define a scenario outline for the subtraction functionality by adding it to ``CalculatorWithTwoOperands.feature``.

```
Scenario Outline: Subtract two operands
	Given the first operand is <operand1>
		And the second operand is <operand2>
	When I do a subtraction calculation
	Then the result should be <result>
```

You'll notice that we can parameterize any portion of any step. Now we want to define the values for the parameters. We do this by providing a table of example values immediately after the scenario outline. Gherkin uses the pipe symbol for data tables, and in the Examples table, we create a column header for each parameter in our outline and specify example values. Each row will be treated as a separate scenario when the runner is executed.

```
Examples: 
      | operand1 | operand2 | result |
      |        8 |        2 |      6 |
      |        4 |        1 |      3 |
      |       22 |       16 |      6 |
```


> Hint: You can format feature files with ``Ctrl+Shift+F`` in Eclipse. This will clean up the indention of steps and properly space data tables for readability. Errors in feature file syntax will prevent proper formatting.

#### Automatic Conversion

There is not much glue code we have to add for this scenario to be ready to run. All we need is to define the When step. We could create a whole new step, or re-purpose our existing when step to be flexible for each math operator.

Let's look at the CucumberSteps class where the When step is defined. We will want to parameterize the operand vernacular so that it can dynamically call the correct operand. Replace the regex with the following for now:

``"^I do an? (addition|subtraction|multiplication|division) calculation$"``

Now we need to add a parameter to the lambda to accept our group expression from the regex. We could make the type a String, but ideally it would be nice to have it provide an instance of the ``Operator`` enum used by the CalculatorHandler.

Cucumber will handle this automatically for us by scanning the enum values for a string match. You can look at the source for the converter [here](https://github.com/cucumber/cucumber-jvm/blob/master/core/src/main/java/cucumber/runtime/xstream/ConverterWithEnumFormat.java).

the whole When step will look like this:

```
When("^I do an? (addition|subtraction|multiplication|division) calculation$", (Operator operator) -> {
	result = calculatorHandler.doOperation(operand1, operand2, operator);
});
```

You can now execute the runner and both scenarios should be passing.

#### Data Table Steps

It's possible to use data tables to define scenario steps. This can make it more efficient to organize Givens, Whens, and Thens into logical groups. We will write a multiplication scenario with the operands provided via a data table:

```
Scenario: Multiply two operands
	Given the operands:
		| operand1 | operand2 |
		| 3        | 6        |
	When I do a multiplication calculation
	Then the result should be 18
```

Go ahead and execute the JUnit runner and copy the generated step from the console output. We will need to convert the data table to a List of Map<String, Integer>. The List contains each row, and each Map is a key/value pair of the column name and value for the specified row. We will grab the values from the first row and set them to our operand fields.

```
Given("^the operands:$", (DataTable dataTable) -> {
	List<Map<String, Integer>> rows = dataTable.asMaps(String.class, Integer.class);
	this.operand1 = rows.get(0).get("operand1");
	this.operand2 = rows.get(0).get("operand2");
});
```

After doing this, rerun the JUnit runner, and all three scenarios should be passing.