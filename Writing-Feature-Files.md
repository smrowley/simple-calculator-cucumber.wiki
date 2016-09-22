The Cucumber Eclipse plugin provides a convenient template for creating feature files. Let's create one under the ``src/main/resources/feature`` feature directory called ``CalculateWithTwoOperands.feature``. You will see that Eclipse automatically populates the contents of the file with a template.

Notice the ``Feature:`` definition line after the comments. Let's change the name to ``Calculate With Two Operands`` Underneath the feature definition, we can put a narrative about our feature. Go ahead and put something like the following:

```
Narrative: 
	As a student in elementary school
	I want a calculator that performs simple math operations on two operands
	So that I can complete my homework in a timely manner
```

Below the narrative, we can add some acceptance criteria for our feature:

```
AC:
	- Calculator accepts two operands
	- Calculator is instructed which math operation to perform
	- Calculator doesnt need to handle error conditions
```