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

Now we can write our first scenario. All scenarios follow a simple format:

```
Given a is ?
And b is ?
When something happens
Then x should be ?
And y should be ?
```

Each scenario can have any number of Givens, Whens, and Thens. You chain them by starting the following steps with ``And``. You can also specify But steps with the Givens that can specify an adverse condition, such as ``But the battery is dead``.

Let's repurpose the first one from the template and name it ``Add two operands``. We'll create two givens for both the operands by replacing the template givens with the following:

```
Given the first operand is 5
And the second operand is 3
```

You'll notice that we are specifying specific values. These are the given values that will be used to define how the addition rule works. Take note how the steps are worded. ``Given the first operand _is_ 5`` It's important to follow the standard of _is_ and _are_ when declaring values. In the Then statements, you will use _should be_ when defining the assertions.