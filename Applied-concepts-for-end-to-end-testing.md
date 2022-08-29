# End-To-End testing
The following entry, regarding End-To-End testing for the JPLag plagiarism scanner, contains in-depth information about the background of program code plagiarism, its importance in terms of end-to-end testing and its design. It explains how plagiarisms are created for end-to-edn testing, the theory behind code adaptations, and their detection metrics. However, only the rough concept of code plagiarism detection is discussed in a way that the creation of the test data can be understood. The information provided is to be used for scientific purposes only. The examples presented are written in the Java programming language, but can be transferred to other programming languages that have a similar syntactic structure. 

## Benefits of End-To-End tests
Automatic testing of an application is a widely used concept to verify code quality and functionality.
Here, the testing of individual interfaces, functions or units must be distinguished from the testing of the entire function. 
The basic principle of End-To-End testing is to verify the intended function of a system, not a single component or unit.

In terms of JPLag, we are referring here to testing plagiarism detection and possibly changing detection rate with adjustments in the source code. The tests are intended to detect changes in recognition and thus prevent unwanted adjustments. In order to ensure this in the case of Jplag, the use of as many and different plagiarisms as possible is necessary.

# Plagiarisms and their backgrounds
The concept of plagiarism is widespread and finds its application in all areas of private and public life. 

- Plagiarism is defined as
> "the process or practice of taking someone else's work or ideas and passing them off as one's own."
[Def. 1e.  Cambridge Online Dictionary](https://dictionary.cambridge.org/dictionary/english/plagiarism)

### Types of plagiarism
Plagiarism exists in various forms, but all of them are aimed at passing off someone else's work as one's own. 
In science, plagiarism often exists in the form of unspecified quotations or changing sentence structure to get around the citation.

This can also be applied to the plagiarism of program code. In this case, program code lines or entire programs are included in the own source code without indicating the source or paying the license for the program. JPlag, on the other hand, specializes in detecting plagiarism in submissions. This means that given programming tasks are tested against each other for plagiarism to prevent that the participants make the source code of others their own.

Unlike the textual content stolen by other scientists, detecting stolen source code is not always trivial. Changing queries, variable names, or program flow can be equated to changing the syntax of a paper. Even if these changes are not supposed to affect the correctness of the program, they are difficult to detect. 

## Detection of code plagiarism

As already described, code plagiarism often results from changes to program code and its flow. Important for the recognition of plagiarism is the agreement of certain parameters/tokens in the recognition workflow. To make this possible the languages must be made syntax-free by the so-called normalization. 

To free the language syntax to be recognized, certain parts of the delivery code must be removed or changed ([Detecting computer code plagiarism in higher education](https://ieeexplore.ieee.org/abstract/document/5196118)):
- divide code into sections where a section is a function
- Make variable and function names constant
- removing blanks or empty lines
- Remove code comments 

As can be seen from these points, the addition of blank lines, comments or spaces is not decisive for plagiarism detection. It is also important to note that adjustments to normalization can be attributed to the above points. This means for the data of the End-To-End tests that a change can be recognized on the basis of the normalization level, if the plagiarism contains only these certain changes.

After the normalization now a comparison of the deliveries could take place. Here this can be based purely on the remaining text or, as in the case of JPLag, tokens are used instead of the program code which converts certain commands of the program into tokens intended for it. Here the language of the delivered code must be defined.

To convert the equality value of the tokens into a degree of similarity there are several algorithms:
- Hamming distance ([Error detecting and error correcting codes](https://ieeexplore.ieee.org/abstract/document/6772729))
- Levenshtein distance ([A Normalized Levenshtein Distance Metric](https://ieeexplore.ieee.org/abstract/document/4160958))
- Damerau-Levenshtein distance ([A technique for computer detection and correction of spelling errors](https://dl.acm.org/doi/abs/10.1145/363958.363994))
- Jaro-Winkler distance ([Text Documents Plagiarism Detection using Rabin-Karp and Jaro-Winkler Distance Algorithms](https://www.researchgate.net/profile/Seng-Hansun/publication/316681173_Text_Documents_Plagiarism_Detection_using_Rabin-Karp_and_Jaro-Winkler_Distance_Algorithms/links/59ad1e16458515d09cdfdc4f/Text-Documents-Plagiarism-Detection-using-Rabin-Karp-and-Jaro-Winkler-Distance-Algorithms.pdf))

In summary, there can be various "attacks" on the detection of plagiarism that relate to the detection methods mentioned above. This will be described in more detail in the following chapters and forms the basis of the test data for the End-To-End tests. It should be noted that the more different and more fine-grained adjustments and use of the following changes are found in the test data, the better the effect of the detection of changes in the detection algorithm. 

## Creation of the test data for the End-To-End tests

In order to be able to create the test data, some examples from science, which have addressed the concealment of plagiarism, were used to ensure the greatest possible coverage of the JPlag functionality. 
Here, the changes were split as finely as possible and applied to the levies. 
The following elaborations were used for this:
- [Detecting source code plagiarism on introductory programming course assignments using a bytecode approach](https://ieeexplore.ieee.org/abstract/document/7910274)
- [Detecting Disguised Plagiarism](https://arxiv.org/abs/1711.02149)

These elaborations provide basic ideas on how a modification of the plagiarized source code can look like or be adapted.
These code adaptations refer to a wide range of changes starting from
adding/removing comments to architectural changes in the deliverables.

- (1) Inserting comments or empty lines
- (2) Changing variable names or function names
- (3) Insertion of unnecessary or changed code lines 
- (4) Changing the program flow (statments and functions must be independent from each other)
  - (1) Variable decleration at the beginning of the program
  - (2) Combining declerations of variables
  - (3) Reuse of the same variable for other functions
- (5) Changing control structures
  - (1) for(...) to while(...)
  - (2) if(...) to switch-case
- (6) Modification of expressions
  - (1) (X < Y) to !(X >= Y) and ++x to x = x + 1
- (7) Splitting and merging statements
  - (1) x = getSomeValue(); y = x- z; to y = (getSomeValue() - Z;
- (8) Inserting unnecessary casts

These changes were now transferred to a base class and thus the plagiarism was created. The named base class was provided with the individual changes. The numbers in the list shown above are intended for the traceability of the test data. Here the test data filenames were named with the respective changes. Example: SortAlgo4d1 contains the changes "Variable decleration at the beginning of the program". If several points are combined this is separated by "_" e.g.: SortAlgo1_3 contains "(1) Inserting comments or empty lines" and "(3) Insertion of unnecessary or changed code lines".

The following code examples show how these changes affect the program code and also how the detection of JPLag behaves.
All the code examples shown and more can be found at [testdata-resources-SortAlgo](https://github.com/jplag/JPlag/tree/master/jplag.endtoend-testing/src/test/resources/languageTestFiles/java/sortAlgo).

### (1) Inserting comments or empty lines

Adding empty lines or comments affects the normalization of the output. If the End-To-End tests fail with these changes, it means that something has changed in the normalization, e.g. removing empty lines or recognizing comments no longer works.

In the following, the modified base class looks like this:

Orginal:
``` java

	public void BubbleSortWithoutRecursion(Integer arr[]) {
		for(int i = arr.length; i > 1 ; i--) {
``` 

Plagiarized:
``` java
/*
	
	Unnecessary comment
	*/
	public void BubbleSortWithoutRecursion(Integer arr[]) {
		//Unnecessary comment
                for(int i = arr.length; i > 1 ; i--) {
``` 

As expected, the resulting outputs have a match of 100% (JPLag result):

``` json
"SortAlgo-SortAlgo1" : {
      "minimal_similarity" : 100.0,
      "maximum_similarity" : 100.0,
      "matched_token_number" : 56
    },
```

### (2) Changing variable names or function names

Changing variable names and function names has, like point 1, also the goal to detect adjustments in the normalization level.
If the End-To-End tests fail with these changes, it means that something has changed in the normalization, e.g. create constants function and variable names.

Orginal:

``` java 
	private final <T> void swap(T[] arr, int i, int j) {
		T t = arr[i];
		arr[i] = arr[j];
		arr[j] = t;
	}
```

Plagiarized:

``` java
	private final <T> void paws(T[] otherArr, int i, int j) {
		T t = otherArr[i];
		otherArr[i] = otherArr[j];
		otherArr[j] = t;
	}
```

As expected, the resulting outputs have a match of 100% (JPLag result):

``` json
"SortAlgo-SortAlgo2" : {
      "minimal_similarity" : 100.0,
      "maximum_similarity" : 100.0,
      "matched_token_number" : 56
    },
```

### (3) Insertion of unnecessary or changed code lines

In contrast to points 1 and 2, the addition of unnecessary code lines reduces the token generation. This has the consequence that the recognition can no longer be 100% sure whether plagiarism is present or not. The failure of the end-to-end tests in these cases means that either the tokens have been adjusted, the normalization has changed the function separation or something has changed in the minimum token numbers. This can be easily seen by running the end-to-end tests in different options. this will be shown in the next result examples. 

Orginal:
``` java
	private final <T> void swap(T[] arr, int i, int j) {
		T t = arr[i];
		arr[i] = arr[j];
		arr[j] = t;
	}
```
Plagiarized:
``` java
private final <T> void swap(T[] arr, int i, int j) {
		var tempVar1 = 0;
		if (true) {
			T t = arr[i];
			arr[i] = arr[j];
			arr[j] = t;
			var tempVar2 = 0;
			tempVar2++;
			tempVar2 = tempVar2 + 1;
		}
	}
```

The results for the recognition already allow first recognition changes. Here the change of the `minimum_token_match` also has an effect on the result, which was not the case with (1) and (2). 

``` json
[{"options" : {
    "minimum_token_match" : 1
  },
"SortAlgo-SortAlgo3" : {
      "minimal_similarity" : 81.159424,
      "maximum_similarity" : 100.0,
      "matched_token_number" : 56
    },
}]
```

``` json 
[{"options" : {
    "minimum_token_match" : 15
  },
"SortAlgo-SortAlgo3" : {
      "minimal_similarity" : 57.971016,
      "maximum_similarity" : 71.42857,
      "matched_token_number" : 40
    },
}]
```

### (4) Changing the program flow (statments and functions must be independent from each other)

This subitem breaks down into three more change methods to maintain fine granularity: 
- (1) Variable decleration at the beginning of the program
```java 
public class SortAlgo4d1 {
	private int firstCounter;
	private int arrayLenght;
	private int swapVarI;
	private int swapVarJ;

```

- (2) Combining declerations of variables
``` java
public class SortAlgo4d2 {
	private int firstCounter,swapVarJ,arrayLenght ,swapVarI;
```

- (3) Reuse of the same variable for other functions
``` java
public class SortAlgo4d3 {
	private int firstCounterAndArrayLenghtAndswapVarJ ,swapVarI;
```

The adjustments to the program flow with previous instantiation of the variables were also made:
Orginal:
``` java
		if (n == 1) 
		{
			return;
		}
```

Plagiarized:
``` java
		firstCounter = n;
		if (firstCounter == 1) {
			return;
		}
```

The results of the individual adjustment are as follows: 
```json
    "SortAlgo-SortAlgo4d1" : {
      "minimal_similarity" : 87.30159,
      "maximum_similarity" : 98.21429,
      "matched_token_number" : 55
    },
     "SortAlgo-SortAlgo4d2" : {
      "minimal_similarity" : 87.5,
      "maximum_similarity" : 100.0,
      "matched_token_number" : 56
    },
    "SortAlgo-SortAlgo4d3" : {
      "minimal_similarity" : 90.32258,
      "maximum_similarity" : 100.0,
      "matched_token_number" : 56
    },
```

### (5) Changing control structures

The change of the control structure in the program also indicates a change of the token generation in case of faulty tests. In contrast to (4), however, these are specially designed for other tokens that are made for if, else, ... structures.

These changes were made to the SortAlgo test data in a plagiarized form. 

Orginal:
``` java
	public void BubbleSortRecursion(Integer arr[], int n) {
		if (n == 1) 
		{
			return;
		}

		for (int i = 0; i < n - 1; i++)
		{
			if (arr[i] > arr[i + 1]) 
			{ 
				swap(arr, i , i+1);
			}
		}
		BubbleSortRecursion(arr, n - 1);
	}
```

Plagiarized:
``` java
	public void BubbleSortRecursion(Integer arr[], int n) {
		switch (n) {
		case 1:
			return;
		}

		int i = 0;
		while(i < n-1)
		{
			var tempBool = arr[i] > arr[i + 1];
			if (tempBool) {
				swap(arr, i, i + 1);
			}
			i++;
		}
		
		BubbleSortRecursion(arr, n - 1);
	}
```

Here it is remarkable which effects the adjustment of the `minimum_token_match` has on the recognition of the plagiarism. 
Changes of the token generation as well as the `minimum_token_match` have an effect on this kind of End-To-End test.

``` json
  "options" : {
    "minimum_token_match" : 1
  },
  "tests" : {
    "SortAlgo-SortAlgo5" : {
      "minimal_similarity" : 82.14286,
      "maximum_similarity" : 82.14286,
      "matched_token_number" : 46
    },
```

``` json
  "options" : {
    "minimum_token_match" : 15
  },
  "tests" : {
    "SortAlgo-SortAlgo5" : {
      "minimal_similarity" : 0.0,
      "maximum_similarity" : 0.0,
      "matched_token_number" : 0
    },
```

### (6) Modification of expressions
Changing the order of compare also changes the order of the program flow which is difficult to determine the exact effect of plagiarism. Here the statements (X < Y) to !(X >= Y) and ++x to x = x + 1 are changed. Since the syntax should be recognized however as expression, the pure change of the expression has little effect on their plagiarism recognition.  

Orginal:
``` java
	public void BubbleSortRecursion(Integer arr[], int n) {
		if (n == 1) 
		{
			return;
		}

		for (int i = 0; i < n - 1; i++)
		{
			if (arr[i] > arr[i + 1]) 
			{ 
				swap(arr, i , i+1);
			}
		}
		BubbleSortRecursion(arr, n - 1);
	}
```

Plagiarized:
``` java
public void BubbleSortRecursion(Integer arr[], int n) {
		if (n != 1) 
		{
			for (int i = 0; !(i >= (n - 1));)
			{
				if (!(arr[i] <= arr[i + 1])) 
				{ 
					swap(arr, i , i+1);
				}
				i = i + 1;
			}
			BubbleSortRecursion(arr, n - 1);
		}
		else
		{
			return;
		}
	}
```

Results: 
``` json
   {
  "options" : {
    "minimum_token_match" : 1
  },
    "SortAlgo-SortAlgo6" : {
      "minimal_similarity" : 83.58209,
      "maximum_similarity" : 100.0,
      "matched_token_number" : 56
    },
```

``` json
  "options" : {
    "minimum_token_match" : 15
  },
    "SortAlgo-SortAlgo6" : {
      "minimal_similarity" : 43.28358,
      "maximum_similarity" : 51.785713,
      "matched_token_number" : 29
    },
```

### (7) Splitting and merging statements
The merging or splitting of statements results in changing the token for the respective plagiarism detection.
Here code lines are either fetched from functions or stored in functions like `x = getSomeValue(); y = x- z;` to `y = (getSomeValue() - Z`. 

Orginal:
``` java 
[...]
          swap(arr, i , i+1);
[...]
          if (arr[innerCounter] > arr[innerCounter + 1]) {
[...]
```

Plagiarized:
``` java
[...]
        swap(arr, i, add(i , 1));
[...]
        if (arr[innerCounter] > arr[add(innerCounter , 1)]) {
[...]
	private int add(int value1, int value2)
	{
		return value1 + value2;
	}
	
	private int subtract(int value1, int value2)
	{
		return value1 - value2;
	}
```

Results:
``` json
  "options" : {
    "minimum_token_match" : 1
  },
  "tests" : {
    "SortAlgo-SortAlgo7" : {
      "minimal_similarity" : 76.712326,
      "maximum_similarity" : 100.0,
      "matched_token_number" : 56
    },
```

``` json
  "options" : {
    "minimum_token_match" : 15
  },
  "tests" : {
    "SortAlgo-SortAlgo7" : {
      "minimal_similarity" : 49.315067,
      "maximum_similarity" : 64.28571,
      "matched_token_number" : 36
    },
```

## Summary

The results and the test coverage of the end-to-end tests strongly depend on the tested plagiarisms. It is also important to use and test many different options of the api offered by Jplag, as these have a direct influence on the detection and are therefore also important for the change detection.

To summarize
- (1) and (2) test normalization level
- (3) to (7) the token generation level

If a result differs only in the options, it is very likely that the change is in the configuration of the `minimum_token_match`. 
This means that if Option1 does not change in the result of the detection but the result in Option2 does, this is the basis of the `minimum_token_match`. 
```
java: (1)SortAlgo-SortAlgo5 --> passed
java: (15)SortAlgo-SortAlgo5 --> failed
```



