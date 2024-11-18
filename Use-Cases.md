# UC1: Visualizing Error Annotations on Text

- Related Requirements:
  - [#1](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Functional-and-non%E2%80%90functional-requirements#error-detection-and-suggestions)
  - [#2](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Functional-and-non%E2%80%90functional-requirements#error-detection-and-suggestions)
  - [#3](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Functional-and-non%E2%80%90functional-requirements#error-detection-and-suggestions)
  - [#4](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Functional-and-non%E2%80%90functional-requirements#error-detection-and-suggestions)
  - [#5](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Functional-and-non%E2%80%90functional-requirements#error-detection-and-suggestions)
- Initiating Actor: Researcher
- Actor’s Goal: See a popup above a grammatical mistake which has correct suggestions in it. The suggestion includes: the correct word and what form the word is of (eg nom form, punctuation, etc)
- Participating Actor: None
- Preconditions: The user has performed a search
- Postconditions: The frontend is restored to original state and doesn’t show popups related to grammatical mistakes.
- Flow of Events for Main Success Scenario:
  - -> 1. The initiating actor clicks on a highlighted word
  - <- 2. The system renders a popup above each grammatical mistake in the sentence
- Flow of Events for Extensions:

  - -> 1a. The initiating actor clicks on a highlighted word
  - <- 2a. The system renders a popup above each grammatical mistake in the sentence
  - -> 3a. The initiating actor clicks on a highlighted word in another sentence
  - <- 4a. The system closes all popups related to the first sentence and repeats the steps to render the popups for the new sentence.

    ***

  - -> 1b. The initiating actor clicks on a highlighted word
  - <- 2b. The system renders a popup above each grammatical mistake in the sentence
  - -> 3b. The initiating actor clicks on a non-highlighted word in another sentence
  - <- 4b. The system closes all popups related to the first sentence

    ***

  - -> 1c. The initiating actor clicks on a highlighted word
  - <- 2c. The system renders a popup above each grammatical mistake in the sentence
  - -> 3c. The initiating actor clicks on a random part of the website so that they stay on the same page
  - <- 4c. Nothing happens related to the annotations

  ***

  - -> 1d. The initiating actor clicks on a highlighted word
  - <- 2d. The system renders a popup above each grammatical mistake in the sentence
  - -> 3d. The initiating actor clicks on a another word in the same sentence
  - <- 4d. Nothing happens related to the annotations

  ***

  - -> 1e. The initiating actor clicks on a non-highlighted word
  - <- 2e. No annotations are rendered

# UC2: Filtering Error Annotations by Category

- Related Requirements:
  - [#9](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Functional-and-non%E2%80%90functional-requirements#search-and-filtering)
  - [#10](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Functional-and-non%E2%80%90functional-requirements#search-and-filtering)
- Initiating Actor: Researcher
- Actor’s Goal: See search results that are colour-coded/highlighted
- Participating Actor: None
- Preconditions: The user has performed a search
- Postconditions: The page only shows the specific type of error annotations
- Flow of Events for Main Success Scenario:
  - -> 1. The researcher clicks on “filter by type of error”
  - <- 2. The system displays a dropdown list of error types
  - -> 3. The researcher selects a type of error
  - <- 4. The system highlights only the words with the specific type of error
- Flow of Events for Extensions:
  - -> 1a. The researcher an error type selected
  - <- 2a. The system responds with the filtered sentences
  - -> 3a. The researcher selects another error type
  - <- 4a. The system responds the new sentences that correspond with the filter type



# UC3: Extended search based off attributes in corpus

- Related Requirements:
  - [#7](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Functional-and-non%E2%80%90functional-requirements#search-and-filtering)
  - [#16](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Functional-and-non%E2%80%90functional-requirements#error-analysis-and-presentation)
- Initiating Actor: Researcher
- Actor’s Goal: Search for sentences bassed off available attributes
- Participating Actor: None
- Preconditions: The user has selected an attribute or attributes to search based off of
- Postconditions: The page renders results which correspond to the search criteria
- Flow of Events for Main Success Scenario:
  - -> 1. The researcher selects the attribute type and value, then clicks search
  - <- 2. The system responds with sentences that have an attribute with the given value
- Flow of Events for Extensions:
  - -> 1a. The researcher hasn't put in any inputs and presses search
  - <- 2a. The system returns nothing

# UC4: Advanced search and visualisation

- Related Requirements:
  - [#6](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Functional-and-non%E2%80%90functional-requirements#error-detection-and-suggestions)
  - [#8](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Functional-and-non%E2%80%90functional-requirements#search-and-filtering)
  - [#18](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Functional-and-non%E2%80%90functional-requirements#error-analysis-and-presentation)
  - [#19](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Functional-and-non%E2%80%90functional-requirements#error-analysis-and-presentation)
- Initiating Actor: Researcher
- Actor’s Goal: To find sentences that have the search term in the suggestion, as well as seeing the results in a more comprehensive way
- Participating Actor: None
- Preconditions: The user is on the search page
- Postconditions: The page renders sentences that also have the search term in the error_correction field, and highlights the words and renders the popups in a more elegant way
- Flow of Events for Main Success Scenario:
  - -> 1. The user searches for a word
  - <- 2. The system responds with sentences containing that word, and incorrect words that have the search term as a correction
  - -> 3. The researcher clicks on a highlighted word
  - <- 4. The system renders a popup on every sentence on the word, and displays how each word is related to each other
- Flow of Events for Extensions:
  - -> 1a. The researcher hasn't put in any inputs and presses search
  - <- 2a. The system returns nothing


# UC5: Corpus adding by logged in user

- Related Requirements:
  - [#11](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Functional-and-non%E2%80%90functional-requirements#corpus-management-and-control)
  - [#12](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Functional-and-non%E2%80%90functional-requirements#corpus-management-and-control)
  - [#13](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Functional-and-non%E2%80%90functional-requirements#corpus-management-and-control)
  - [#14](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Functional-and-non%E2%80%90functional-requirements#corpus-management-and-control)
- Initiating Actor: Researcher
- Actor’s Goal: To add a new corpus to the system and configure it
- Participating Actor: None
- Preconditions: The user is not logged in
- Postconditions: The corpus is selectable and queriable
- Flow of Events for Main Success Scenario:
  - -> 1. The researcher logs in
  - <- 2. The system displays a success message and displays a "add corpus" button
  - -> 3. The researcher adds a .vrt annotated corpus file via the "add corpus" button
  - <- 4. The system encodes the file and allows it to be selected in the frontend
- Flow of Events for Extensions:
  - -> 1a. The researcher logs in
  - <- 2a. The system displays a success message and displays a "add corpus" button
  - -> 3a. The researcher adds a .vrt annotated corpus file via the "add corpus" button
  - <- 4a. The system returns an error message if it failed the encoding process
  ***
  - -> 1b. The researcher logs in
  - <- 2b. The system displays a success message and displays a "add corpus" button
  - -> 3b. The researcher adds a .vrt annotated corpus file via the "add corpus" button
  - <- 4b. The system encodes the file and allows it to be selected in the frontend
  - -> 5b. The researcher configures the corpus
  - <- 6b. The system acknowledges the changes
  ***
  - -> 1c. The researcher requests access
  - <- 2c. The system displays a popup asking for their email and reason/explination
  - -> 3c. The researcher fills out the form and clicks send
  - <- 4c. The system automatically sends an email to the client

# UC6: Visualizing Syntax Trees
- Related Requirements:
  - [#20](https://github.com/PMark-est/SoftwareProjectUT24/wiki/Functional-and-non%E2%80%90functional-requirements#annotation)
  - Initiating Actor: Researcher
  - Actor’s Goal: To view the sentence as a dependency tree
  - Participating Actor: None
  - Preconditions: A search has been performed
  - Postconditions: A modal pops up containing the dependency tree
- Flow of Events for Main Success Scenario:
  - -> 1. The researcher clicks on a word
  - <- 2. The system displays the metainfo of that word
  - -> 3. The researcher clicks on the button "show tree" in the metadata
  - <- 4. The system renders a modal with the dependency tree