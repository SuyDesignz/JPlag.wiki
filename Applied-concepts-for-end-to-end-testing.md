## End-To-End testing
The following entry, regarding End-To-End testing for the JPLag plagiarism scanner, contains in-depth information about the background of program code plagiarism, its importance in terms of end-to-end testing and its design. It explains how plagiarisms are created for end-to-edn testing, the theory behind code adaptations, and their detection metrics. However, only the rough concept of code plagiarism detection is discussed in a way that the creation of the test data can be understood. The information provided is to be used for scientific purposes only. The examples presented are written in the Java programming language, but can be transferred to other programming languages that have a similar syntactic structure. 

### Benefits of End-To-End tests
Automatic testing of an application is a widely used concept to verify code quality and functionality.
Here, the testing of individual interfaces, functions or units must be distinguished from the testing of the entire function. 
The basic principle of End-To-End testing is to verify the intended function of a system, not a single component or unit.

In terms of JPLag, we are referring here to testing plagiarism detection and possibly changing detection rate with adjustments in the source code. The tests are intended to detect changes in recognition and thus prevent unwanted adjustments. In order to ensure this in the case of Jplag, the use of as many and different plagiarisms as possible is necessary.

## Plagiarisms and their backgrounds
The concept of plagiarism is widespread and finds its application in all areas of private and public life. 

- Plagiarism is defined as
> "the process or practice of taking someone else's work or ideas and passing them off as one's own."
[Def. 1e.  Cambridge Online Dictionary](https://dictionary.cambridge.org/dictionary/english/plagiarism)

### Types of plagiarism
Plagiarism exists in various forms, but all of them are aimed at passing off someone else's work as one's own. 
In science, plagiarism often exists in the form of unspecified quotations or changing sentence structure to get around the citation.

This can also be applied to the plagiarism of program code. In this case, program code lines or entire programs are included in the own source code without indicating the source or paying the license for the program. JPlag, on the other hand, specializes in detecting plagiarism in submissions. This means that given programming tasks are tested against each other for plagiarism to prevent that the participants make the source code of others their own.

Unlike the textual content stolen by other scientists, detecting stolen source code is not always trivial. Changing queries, variable names, or program flow can be equated to changing the syntax of a paper. Even if these changes are not supposed to affect the correctness of the program, they are difficult to detect. 

### Detection of code plagiarism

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

### Creation of the test data for the End-To-End tests



### Offene Themen

- welche arten von Plagiaten gibt es
>  https://www.ox.ac.uk/students/academic/guidance/skills/plagiarism (vorallem Paraphrasing , Auto-plagiarism)

> https://arxiv.org/abs/1801.06323

- was ist code-Plagiatismus
> [Detecting computer code plagiarism in higher education](https://ieeexplore.ieee.org/abstract/document/5196118)
- welche arten von Code plagiaten gibt es
- wie wurden die testdaten für die EndToEnd tests erstellt mit deren wissenschaftlichen Hintergründen (Daten, Plagiatarten und Metriken)
