# Functional requirements

## Error Detection and Suggestions

### MUST HAVE

1. As a researcher, I want a popup above a grammar mistake suggesting correct grammar so I can analyze it more conveniently.
   - [UC1](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Use-Cases#uc1-visualizing-error-annotations-on-text)
   - [#7](https://github.com/PMark-est/SoftwareProjectUT24/issues/7)
   - [#10](https://github.com/PMark-est/SoftwareProjectUT24/issues/10)
   - Status: Finished
2. As a researcher, I want a popup above a spelling mistake suggesting the correct word so I can analyze it more conveniently.
   - [UC1](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Use-Cases#uc1-visualizing-error-annotations-on-text)
   - [#7](https://github.com/PMark-est/SoftwareProjectUT24/issues/7)
   - [#10](https://github.com/PMark-est/SoftwareProjectUT24/issues/10)
   - Status: Finished
3. As a researcher, I want grammar mistakes to be highlighted so they can be found faster.
   - [UC1](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Use-Cases#uc1-visualizing-error-annotations-on-text)
   - [#8](https://github.com/PMark-est/SoftwareProjectUT24/issues/8)
   - [#9](https://github.com/PMark-est/SoftwareProjectUT24/issues/9)
   - Status: Finished
4. As a researcher, I want spelling mistakes to be highlighted so they can be found faster.
   - [UC1](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Use-Cases#uc1-visualizing-error-annotations-on-text)
   - [#8](https://github.com/PMark-est/SoftwareProjectUT24/issues/8)
   - [#9](https://github.com/PMark-est/SoftwareProjectUT24/issues/9)
   - Status: Finished
5. As a researcher, I want to see why something is a mistake so I can conduct my research more conveniently.
   - [UC1](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Use-Cases#uc1-visualizing-error-annotations-on-text)
   - [#11](https://github.com/PMark-est/SoftwareProjectUT24/issues/11)
   - Status: Finished

### WON'T HAVE

6. As a researcher, I want to see what words are related, so I can understand the intended structure of the sentence.
   - [UC4](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Use-Cases#uc4-advanced-search-and-visualisation)
   - [#28](https://github.com/PMark-est/SoftwareProjectUT24/issues/28)

## Search and Filtering

### MUST HAVE

7. As a researcher, I want there to be a drop-down list of all the types of an attribute(e.g lemma: "to be", "tree", etc as drop-down list).

   - [UC3](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Use-Cases#uc3-extended-search-based-off-attributes)
   - [#23](https://github.com/PMark-est/SoftwareProjectUT24/issues/23)
   - Status: Finished

8. As a researcher, I want to search for sentences based off the correction, so that I find incorrect sentences based on the correction.
   - [UC4](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Use-Cases#uc4-advanced-search-and-visualisation)
   - [#20](https://github.com/PMark-est/SoftwareProjectUT24/issues/20)
   - Status: Finished
9. As a researcher, I want to filter sentences based on error type so I can better study certain errors.
   - [UC2](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Use-Cases#uc2-filtering-error-annotations-by-category)
   - [#15](https://github.com/PMark-est/SoftwareProjectUT24/issues/15)
   - Status: Finished

### SHOULD HAVE

10. As a researcher, I want to be able to differentiate between grammar and spelling mistakes so that I can more conveniently conduct research.
    - [UC2](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Use-Cases#uc2-filtering-error-annotations-by-category)
    - [#16](https://github.com/PMark-est/SoftwareProjectUT24/issues/16)
    - Status: Finished

## Corpus Management and Control

### SHOULD HAVE

11. As a researcher, I want to log in securely and access restricted corpuses so that only authorized users can view sensitive data.
    - [UC5](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Use-Cases#uc5-corpus-adding-by-logged-in-user)
    - [#21](https://github.com/PMark-est/SoftwareProjectUT24/issues/21)
    - Status: Unassigned

### COULD HAVE

12. As a researcher, I want to be able to edit the config files of the corpus, so that I can add different search/metadata features to the sentences.
    - [UC5](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Use-Cases#uc5-corpus-adding-by-logged-in-user)
    - [#26](https://github.com/PMark-est/SoftwareProjectUT24/issues/26)
    - Status: Unassigned
13. As a researcher, I want to be able to add new corpuses through the interface so we can add more data easily.
    - [UC5](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Use-Cases#uc5-corpus-adding-by-logged-in-user)
    - [#21](https://github.com/PMark-est/SoftwareProjectUT24/issues/21)
    - Status: Unassigned
14. As an unauthorized researcher, I want to be able to request access from the interface so I can conveniently request permission.
    - [UC5](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Use-Cases#uc5-corpus-adding-by-logged-in-user)
    - [#27](https://github.com/PMark-est/SoftwareProjectUT24/issues/27)
    - Status: Unassigned
15. As a researcher, I want to specify whether a positional attribute should behave as a dropdown menu or a textual search in the extended search feature, so that pointless attributes aren't rendered as dropdown lists (for example a dropdown list containing every word is pointless)
    - Status: Unassigned

## Error Analysis and Presentation

### MUST HAVE

16. As a researcher, I want to choose the presentation mode of the results (KWIC or Context) so I can choose the most comfortable mode for my needs.
    - [#22](https://github.com/PMark-est/SoftwareProjectUT24/issues/22)
    - Status: Finished
17. As a researcher, I want to search based off of additional details of a sentence and its words (e.g., morphological properties, sentence source).
    - [UC3](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Use-Cases#uc3-extended-search-based-off-attributes)
    - [#19](https://github.com/PMark-est/SoftwareProjectUT24/issues/19)
    - Status: Unassigned

### COULD HAVE

18. As a researcher, I want different types of errors to be highlighted in different colors, so that I can more easily identify the same type of errors.
    - [UC4](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Use-Cases#uc4-advanced-search-and-visualisation)
    - [#24](https://github.com/PMark-est/SoftwareProjectUT24/issues/24)
    - Status: Finished
19. As a researcher, I want to be able to see all the errors on a given sentence so that I can better understand what the corrected sentence looks like.
    - [UC4](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Use-Cases#uc4-advanced-search-and-visualisation)
    - [#25](https://github.com/PMark-est/SoftwareProjectUT24/issues/25)
    - Status: Finished

## Export and Annotation

### COULD HAVE

20. As a researcher, I want to be able to view the sentence as a dependency tree, so that I am able to see what words are related to each other and how they are (i.e one word is another ones verb etc)
    - Status: Unassigned
21. As a researcher, I want to filter the sentences such that only one error type is annotated at a time, so that I can more conveniently analyze a certain type of mistake.
    - Status: Unassigned
22. As a researcher, I want to be able to generate a vrt base file from generic text that is either html or just unstructured text, so that I don't painstakingly have to do it by hand. 

## Won’t Have Features

### WON'T HAVE

23. As a researcher, I want to be able to edit the corpus XML from the interface so I can conveniently make changes to it.
24. As a researcher, I want to search for specific error types or patterns across the entire corpus so I can conduct detailed studies on particular linguistic issues.

# Non-functional requirements

## Usability

1. As a researcher, I want the interface to work seamlessly on all modern browsers, so I can access it from any browser of my choice.
2. As a researcher, I want the graphical interface to be intuitive, so I can easily navigate through error categories and annotations without needing extensive training.
3. As a researcher, I want to be able to choose the UI language, so I can interact with the system in my preferred language.

## Performance

4. As a researcher, I want the error-annotated text to load in less than 2 seconds for texts under 10,000 words, so I can analyze data quickly without delays.
5. As a researcher, I want the system to display error annotations accurately and without corruption, so I can trust the data when analyzing learner language.

## Reliability

6. As a researcher, I need the system to be available 99.9% of the time, so I can access the error-annotated corpus whenever I need without worrying about system downtime.

## Maintainability

7. As a developer, I want the system to be easy to update and maintain, so that bug fixes and updates can be deployed without breaking existing features.
