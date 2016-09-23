#### Tagging

A very powerful feature in cucumber is the ability to tag scenarios and features. This is done in a similar format to Java annotations. You can specify as many tags as you want on the scenario and/or feature level, and can even tag sets of examples from scenario outlines.

Tags can be used to categorize functionality, the state of features or scenarios or anything else you can think of. Here are common examples of how to use tags:

##### Tagging A Feature
```
@completed
Feature: Some feature
```

##### Tagging A Scenario
```
@needsFix @Division
Scenario: Some Division Scenario
```

##### Tagging Examples

You can specify multiple sets of examples for an outline and tag them differently. This example could exclude examples that haven't been implemented yet.
```
Scenario Outline: Some scenario
...

@completed
Examples:
...

@notImplemented
Examples:
...
```

#### JUnit Runner Filtering
The ``@CucumberOptions`` annotation on JUnit runners has a tags attribute that can be used to filter tags for eligibility. By default a tag is whitelisted, but a preceding tilde makes it blacklisted.

``@CucumberOptions(features = "src/test/resources/features", glue = "org.example.calculator.cucumber.steps", strict = true, tags = {"@tag", "~@skip"})``

#### Before and After Hooks Filtering

You can define before and after scenario hooks that are specific to tags like so:
```
After(new String[]{"@someTag", "~@notThisTag"}, () -> {
	// do cleanup for specific tag
});
```

> Hint: Tags can be formatted in any way, but remember that they will be case sensitive!