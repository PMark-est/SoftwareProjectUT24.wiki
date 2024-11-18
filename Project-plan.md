# Project plan

## Roles

Marko: Project manager, Programmer, Tester

- Iteration 1: writing initial documentation
- Iteration 2: use case writing, user story writing, coding, testing
- Iteration 3: use case writing, coding, testing
- Iteration 4: coding, testing

Ilja: Lead Programmer

- Iteration 1: writing initial documentation
- Iteration 2: coding
- Iteration 3: coding
- Iteration 4: coding

Anton: Lead Designer

- Iteration 1: writing initial documentation
- Iteration 2: design
- Iteration 3: design
- Iteration 4: design

Kris: Programmer, tester

- Iteration 1: writing initial documentation
- Iteration 2: coding, testing
- Iteration 3: coding, testing
- Iteration 4: coding, testing

### Communication means

Communication among the team members happens mainly in Discord on agreed times. Communication between the team and the customer happens in Microsoft Teams on agreed times as well.

## Work process

### How and using what materials the customer is going to understand what you are going to build?

We're going to build upon the framework which they have set up. We will have a mock version of their website which we will develop the features for. On the meetings they will give us feedback based on the functionality we've added (what they'd like changed, what they think it should do, etc...).

### How do you determine that the customer is accepting your solution proposal?

We will determine if the customer accepts the solution during the meetings. If they think it's good and don't have anything to add, that's how we consider it finished.

### How you are internally going to build the accepted solution (who assigns the tasks, who is going to implement it, will the tests be written, will code be reviewed, who is going to verify, who is doing the validation, etc.).

The tasks are preliminarily assigned by the project manager. After which we discuss them to see if everyone is in agreeance. We have 2 primary programmers and 2 testers who will test the code. The lead programmer will review the code of his _assistant_ programmer.

### When do you consider something ready to be delivered to the customer for review?

Something is ready to be delivered when the corresponding issues are closed, the code has been reviewed and tests passed.

### How do you gather feedback from the customer and/or end users?

The customer gives feedback during meetings: the team demonstrates the new completed feature and the customer approves it or declines and gives additional instructions.

### What is the definition of DONE on a task?

A task is done when the corresponding issue or issues are closed, the associated code is reviewed and tested and the functionality is approved by the customer.

## Scope (estimated hours are per person)

### Iteration 1: Requirements engineering, 2 weeks, total required time: 4x25h

- Conduct interview with client (2h, high priority)
- Schedule interview with the client (15 min).
- Prepare interview questions focusing on core functionalities, key use cases, and restrictions (30 min).
- Conduct an interview with the customer (1.5h).
- Document raw notes and findings for use in requirement analysis (15 min).
- Document functional and nonfunctional requirements (2h, high priority)
- Review interview notes and categorize requirements (45 min).
- Write functional requirements: what the system should do (e.g., user authentication, error annotation display) (45 min).
- Write nonfunctional requirements: performance, usability, security, etc. (30 min).
- Document core use cases (1.5h, medium priority)
- Identify at least two primary use cases (e.g., researchers viewing error-annotated texts) (30 min).
- Draft descriptions of use cases including steps and actors involved (e.g., teacher, researcher). (1h)
- Document product vision (1.5h, high priority)
- Write the ‘what’ part (20 min).
- Write the ‘why’ part (20 min).
- Write the who’ part (20 min).
- Write the summary according to Moore's template (30 min).
- Make project plan (4h, high priority)
- Assign team roles and document responsibilities (30 min).
- Define communication strategies (internal and with the customer) (30 min).
- Plan the iteration structure and timelines (30 min).
- Define the process for delivering features (who assigns tasks, code review, validation, etc.) (1h).
- Define the process for receiving and incorporating customer feedback (30 min).
- Finalize and review the project plan with the team for agreement (1h).

## Iteration 2: Initial development, 3 weeks: 177 total hours (46, 39, 38, 54, hours individually)

- Implement use case 1 (25h)
  - Backend: Set up API to fetch error-annotated data from Korp (3h).
  - Frontend: Implement UI for displaying text with annotations, using different colors for error categories (5h).
  - Testing: Write unit tests for backend and frontend components, ensuring data is fetched and displayed correctly (2h).
  - Meeting with customer and feedback retro (2h)
  - Prepare demo of use case 1 (30 min).
  - Conduct a meeting and gather feedback from the customer on the implemented use case (1h).
  - Document feedback and discuss any required changes with the team (30 min).
  - Refine implementation of use case 1 if needed (5h, medium priority)
  - Review customer feedback and create a list of required changes (30 min).
  - Modify backend or frontend components as needed (3h).
  - Re-test the updated implementation to ensure all feedback is addressed (1.5h).
- Implement use case 2 (25h)
  - Backend: Develop filter logic in API to request specific error categories (3h).
  - Frontend: Create UI components to allow users to select and apply filters to the displayed annotations (5h).
  - Testing: Write tests for filtering functionality to ensure the correct data is displayed (2h).
  - Meeting with customer and feedback retro (2h, high priority)
  - Prepare demo of use case 2 (30 min).
  - Conduct a meeting and collect feedback from the customer (1h).
  - Document feedback and discuss with the team (30 min).
  - Refine implementation of use case 2 if needed (5h)
  - Review feedback and determine necessary refinements (30 min).
  - Adjust backend or frontend functionality as per customer suggestions (3h).
  - Perform final tests to ensure the feature meets customer expectations and works as intended (1.5h).

## Iteration 3, 3 weeks, total hours: 182h (45h, 50h, 40h, 47h, individual work)

- Implementation of use case 3 (55hrs)
  - Implement issue [#23](https://github.com/PMark-est/SoftwareProjectUT24/issues/23) (30hrs)
  - Implement Issue [#19](https://github.com/PMark-est/SoftwareProjectUT24/issues/19) (25hrs)
- Designer comes up with a user friendly design (20hrs)
- Implement design (4hrs)
- Fix any bugs we've discovered (5hrs)
- Meeting with client (3hrs)
  - Discuss feature (0.5hrs)
  - Gather feedback (0.5hrs)
  - Retro with team (2hrs)
- Refine use case 3 if needed (10hrs)
- Implentation of use case 4 (75rhs)
  - Implementation of issue [#20](https://github.com/PMark-est/SoftwareProjectUT24/issues/20) (15hrs)
  - Implementation of issue [#24](https://github.com/PMark-est/SoftwareProjectUT24/issues/24) (15hrs)
  - Implementation of issue [#25](https://github.com/PMark-est/SoftwareProjectUT24/issues/25) (15hrs)
  - Implementation of issue [#28](https://github.com/PMark-est/SoftwareProjectUT24/issues/28) (30hrs)
- Designer comes up with a user friendly design (35hrs)
- Implement design (9hrs)
- Fix any bugs we've discovered (4hrs)
- Meeting with client (3hrs)
  - Discuss feature (0.5hrs)
  - Gather feedback (0.5hrs)
  - Retro with team (2 hrs)
- Refine use case 4 if needed (15hrs)

## Iteration 4, 3 weeks, total hours:

- Implentation of use case 5 (55hrs)
  - Implementation of issue [#21](https://github.com/PMark-est/SoftwareProjectUT24/issues/21) (25hrs)
  - Implementation of issue [#26](https://github.com/PMark-est/SoftwareProjectUT24/issues/26) (20hrs)
  - Implementation of issue [#27](https://github.com/PMark-est/SoftwareProjectUT24/issues/27) (10hrs)
- Designer comes up with a user friendly design (15hrs)
- Implement design (4hrs)
- Fix any bugs we've discovered (3hrs)
- Meeting with client (3hrs)
  - Discuss feature (0.5hrs)
  - Gather feedback (0.5hrs)
  - Retro with team (2hrs)
- Refine use case 5 if needed (10hrs)

- Implentation of use case 6 (40hrs)
- Fix any bugs we've discovered (10hrs)
- Meeting with client (2hrs)
  - Discuss feature (0.5hrs)
  - Gather feedback (0.5hrs)
  - Retro with team (1hrs)
- Refine use case 6 if needed (20hrs)

- Implementation of one off user stories not related to use cases (30h)