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

### Transformers

There is not much glue code we have to add for this scenario to be ready to run. All we need is to define the When step. We could create a whole new step, or re-purpose our existing when step to be flexible for each math operator.

Let's look at the CucumberSteps class where the When step is defined. We will want to parameterize the operand vernacular so that it can dynamically call the correct operand. Replace the regex with the following for now:

``"^I do a(n addition| subtraction| multiplication| division) calculation$"``

Now we need to add a parameter to the lambda to accept our group expression from the regex. We could make the type a String, but ideally it would be nice to have it provide an instance of the Operator enum used by the CalculatorHandler. We can do this with a transformer.

Create a new class called ``OperatorTransformer`` under the ``org.example.calculator.cucumber.steps`` package for now. We will make the class extend ``cucumber.api.Transformer`` with a generic type of the ``Operator`` enum. Go ahead and implement the abstract method like so:

```
@Override
public Operator transform(String operator) {
	return Operator.getByDesc(operator);
}
```

Now go back to the CalculatorSteps When step, and add the following parameter to the lambda:

``@Transform(OperatorTransformer.class) Operator operator``

You'll see that we now have the Operator enum, and are using the ``@Transform`` annotation on the parameter to specify our new ``OperatorTransformer``. Cucumber will scan for this annotation and knows to use the ``OperatorTransformer`` to convert the string group expression to the Operator enum.