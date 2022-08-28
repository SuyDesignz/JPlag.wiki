## End-To-End testing
The following entry, regarding End-To-End testing for the JPLag plagiarism scanner, contains in-depth information about the background of program code plagiarism, its importance in terms of end-to-end testing and its design. It explains how plagiarisms are created for end-to-edn testing, the theory behind code adaptations, and their detection metrics. 
The information provided is to be used for scientific purposes only. The examples presented are written in the Java programming language, but can be transferred to other programming languages that have a similar syntactic structure. 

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


### Offene Themen

- welche arten von Plagiaten gibt es
>  https://www.ox.ac.uk/students/academic/guidance/skills/plagiarism (vorallem Paraphrasing , Auto-plagiarism)

> https://arxiv.org/abs/1801.06323

- was ist code-Plagiatismus
> [Detecting computer code plagiarism in higher education](https://ieeexplore.ieee.org/abstract/document/5196118)
- welche arten von Code plagiaten gibt es
- wie wurden die testdaten für die EndToEnd tests erstellt mit deren wissenschaftlichen Hintergründen (Daten, Plagiatarten und Metriken)
