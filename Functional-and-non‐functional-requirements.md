# Functional requirements

## Error Detection and Suggestions

### MUST HAVE

1. As a researcher, a popup above a grammar mistake suggesting correct grammar so I can analyze it more conveniently.
Related Use Case: UC-#1
Status: Pending
2. As a researcher, I want a popup above a spelling mistake suggesting the correct word so I can analyze it more conveniently.
Related Use Case: UC-#1
Status: Pending
3. As a researcher, I want grammar mistakes to be highlighted so they can be found faster.
Related Use Case: UC-#1
Status: Pending
4. As a researcher, I want spelling mistakes to be highlighted so they can be found faster.
Related Use Case: UC-#1
Status: Pending
5. As a researcher, I want to see why something is a mistake so I can conduct my research more conveniently.
Related Use Case: UC-#1
Status: Pending

### SHOULD HAVE

6. As a researcher, I would like to be able to see what words are related, so I can understand the intended structure of the sentence.
Related Use Case: UC-#1
Status: Pending

## Search and Filtering

### MUST HAVE

7. As a researcher, I want to search for sentences containing the search word so I can find the exact sentences I need.
Status: Pending
8. As a researcher, I want to search for words that begin with, end with, or contain the search word so I can find the exact sentences I need.
Status: Pending
9. As a researcher, I want to filter sentences based on error type so I can better study certain errors.
Related Use Case: UC-#2
Status: Pending

### SHOULD HAVE

10. As a researcher, I want to be able to differentiate between grammar and spelling mistakes so that I can more conveniently conduct research.
Related Use Case: UC-#2
Status: Pending

## Corpus Management and Control

### SHOULD HAVE

11. As a researcher, I want to log in securely and access restricted corpuses so that only authorized users can view sensitive data.
Status: Pending

### COULD HAVE

12. As a researcher, I want to choose between different corpuses used during the search so I can control the source of the result sentences.
Status: Pending
13. As a researcher, I want to be able to add new corpuses through the interface so we can add more data easily.
Status: Pending
14. As an unauthorized researcher, I want to be able to request access from the interface so I can conveniently request permission.
Status: Pending

## Error Analysis and Presentation

### MUST HAVE

15. As a researcher, I want to choose the presentation mode of the results (list, syntax tree, KWIC, map, etc.) so I can choose the most comfortable mode for my needs.
Status: Pending
16. As a researcher, I want to see additional details of a sentence and its words (e.g., morphological properties, sentence source) by clicking on words so I can access this information when needed.
Status: Pending
17. As a researcher, I want a syntax tree for each sentence so I can analyze the sentence structure.
Status: Pending

### SHOULD HAVE

18. As a researcher, I want to click on a word to view details of the mistake, such as error type and suggested corrections, so I can do a deeper analysis.
Status: Pending
19. As a researcher, I want to view error statistics (total errors, error type frequencies) for a text or corpus so I can better understand error patterns.
Status: Pending

## Export and Annotation

### COULD HAVE
20. As a researcher, I want to export search results in a common format so I can work on them using external tools.
Status: Pending
21. As a researcher, I want to annotate mistakes so that I don’t have to edit XML by hand.
Status: Pending
22. As a researcher, I want to annotate what words are related to each other so that I don’t have to edit XML by hand.
Status: Pending

## Won’t Have Features

### WON'T HAVE

23. As a researcher, I want to be able to edit the corpus XML from the interface so I can conveniently make changes to it.
24. As a researcher, I want to search for specific error types or patterns across the entire corpus so I can conduct detailed studies on particular linguistic issues.


# Non-functional requirements

## Usability
1. As a researcher, I want the interface to work seamlessly on all modern browsers, so I can access it from any browser of my choice.
Priority: High
2. As a researcher, I want the graphical interface to be intuitive, so I can easily navigate through error categories and annotations without needing extensive training.
Priority: High
3. As a researcher, I want to be able to choose the UI language, so I can interact with the system in my preferred language.
Priority: Medium

## Performance
4. As a researcher, I want the error-annotated text to load in less than 2 seconds for texts under 10,000 words, so I can analyze data quickly without delays.
Priority: High
5. As a researcher, I want the system to display error annotations accurately and without corruption, so I can trust the data when analyzing learner language.
Priority: High

## Reliability
6. As a researcher, I need the system to be available 99.9% of the time, so I can access the error-annotated corpus whenever I need without worrying about system downtime.
Priority: High

## Maintainability
7. As a developer, I want the system to be easy to update and maintain, so that bug fixes and updates can be deployed without breaking existing features.
Priority: High