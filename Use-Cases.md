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
- Actor’s Goal: Display only specific types of error annotations
- Participating Actor: None
- Preconditions: The user has performed a search
- Postconditions: The page only shows the specific type of error annotations
- Flow of Events for Main Success Scenario:
  - -> 1. The researcher clicks on “filter by type of error”
  - <- 2. The system displays a dropdown list of error types
  - -> 3. The researcher selects a type of error
  - <- 4. The system highlights only the words with the specific type of error
- Flow of Events for Extensions:
  - -> 3a. The researcher doesn’t select anything
  - <- 3a1. The system highlights every word with an error
