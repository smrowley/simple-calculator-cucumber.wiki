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

You'll notice that we can parameterize any portion of any step. Now we want to define the values for the parameters. We do this by providing a table of example values immediately after the scenario outline:

```
Examples: 
      | operand1 | operand2 | result |
      |        8 |        2 |      6 |
      |        4 |        1 |      3 |
      |       22 |       16 |      6 |
```


> Hint: You can format feature files with ``Ctrl+Shift+F`` in Eclipse. This will clean up the indention of steps and properly space data tables for readability. Errors in feature file syntax will prevent proper formatting.

