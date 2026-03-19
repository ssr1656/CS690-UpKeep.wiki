Welcome to the CS690-UpKeep wiki!
### Assigned Scenario
**Scenario: A Day in the Life of Daniel**

**Morning**
Daniel notices a dripping faucet in the kitchen as he prepares his morning coffee. “Didn’t I just fix this a few months ago?”hewonders, trying to remember when he last did any plumbing repairs. He jots it down in hisphone’snotes app but feels likehe’sforgetting other pending tasks.


**Late Morning**
While working from home, Daniel gets a call from his neighbor, reminding him about the annual gutter cleaning. “Thanks for the reminder,” Daniel says, realizing hehasn’teven thought about it since last year’s rainy season.


**Lunch**
During lunch, Daniel browses online for advice on improving home efficiency. He finds an article suggesting seasonal maintenance tasks like checking the HVAC system. “I should add that to my to-do list,” he mutters, but his list is already cluttered with unrelated tasks.


**Afternoon**
After a quick trip to the hardware store, Daniel realizeshe’sbought supplies for several home repairs buthasn’tprioritized what needs to be done first. “It’s like I’m buying things for problems I haven’t even decided to fix yet,” he says, frustrated by his lack of organization.


**Evening**
Daniel reflects on his day, staring at a calendar filled with random scribbles about repairs and chores. “If I could track everything and set reminders, I’d feel a lot more in control,” he thinks, vowing to get more organized.


### Business Requirement
The Upkeep system is an application designed to help homeowners track the maintenance history of their property and schedule recurring tasks. The primary goal is to replace disorganized note-taking with a structured history and automated reminders, ensuring that homeowners remain aware of seasonal duties and the frequency of past repairs.

### Use Cases
* UC-01: Manage Home Assets: Create and view a list of items that require maintenance (e.g., HVAC, Kitchen Sink, Lawn Mower).
  * [FR-1.1: The system shall store asset details including a Unique ID, Name, and Location.](https://github.com/ssr1656/CS690-UpKeep/issues/1)
  * [FR-1.2: The system shall allow the user to delete an asset and all its associated history.](https://github.com/ssr1656/CS690-UpKeep/issues/2)
* UC-02: Log Maintenance Events: Record when a specific repair or check-up was completed for an asset.
  * [FR-2.1: The system shall allow users to input a date, a description of work, and the cost of the repair.](https://github.com/ssr1656/CS690-UpKeep/issues/3)
  * [FR-2.2: The system shall validate that a maintenance date cannot be in the future.](https://github.com/ssr1656/CS690-UpKeep/issues/4)

* UC-03: View Maintenance History: Retrieve a chronological list of all past actions taken on a specific asset
  * [FR-3.1: The system shall display logs sorted from most recent to oldest for a selected asset.](https://github.com/ssr1656/CS690-UpKeep/issues/5)
  * [FR-3.2: The system shall calculate the "Days Since Last Service" for the selected asset.](https://github.com/ssr1656/CS690-UpKeep/issues/6)

* UC-04: Manage Recurring Schedules: Define how often a task should be repeated
  * [FR-4.1: The system shall allow users to set a "Frequency in Days" for any asset (e.g., 365 for annual).](https://github.com/ssr1656/CS690-UpKeep/issues/7)
  * [FR-4.2: The system shall calculate the "Next Due Date" by adding the frequency to the last log entry date.](https://github.com/ssr1656/CS690-UpKeep/issues/8)

* UC-05: Dashboard Overview: A single view showing upcoming tasks and "overdue" items based on the current date.
  * [FR-5.1: The system shall display a list of all assets whose "Next Due Date" is less than or equal to the current system date.](https://github.com/ssr1656/CS690-UpKeep/issues/9)
  * [FR-5.2: The system shall color-code "Overdue" tasks in red for high visibility.](https://github.com/ssr1656/CS690-UpKeep/issues/10)

* Non-Functional Requirement
  * [NFR: The system must save all data to a local file](https://github.com/ssr1656/CS690-UpKeep/issues/11)

* Constraints
  * The UI will be console-based.
  * We will use the latest version of dotnet

* Prototype
  * [Prototype link](https://github.com/ssr1656/CS690-UpKeep/wiki/Prototype)

* Prioritization
   <html><head></head><body>
Priority | ID | Reasoning for Daniel's Project
-- | -- | --
High | FR-1.1 | The Foundation: You cannot log a repair if the the Assest doesn't exist in the database.
High | FR-2.1 | Core Value: This solves Daniel’s frustration of forgetting what he did. This is the primary data entry point.
High | FR-3.1 | Information Retrieval: Daniel needs to see his most recent fix first to answer: "Didn't I just fix this?"
High | FR-5.1 | Visibility: Gives Daniel the "control" he craves by seeing everything he owns in one list.
Medium | FR-2.2 | Data Integrity: Ensures the history is accurate. 
Medium | FR-3.2 | Insights: Does the mental math for Daniel. Uses C# TimeSpan to show "Fixed 45 days ago."
Medium | FR-5.2 | User Experience: Provides a quick visual cue so Daniel knows exactly what to focus on today.
Low | FR-1.2 | Cleanup: Necessary for long-term use, but not critical.
Low | FR-4.1 | Automation: A "nice-to-have" that requires extra logic to handle different intervals (30 days vs 365 days).
Low | FR-4.2 | Proactive Planning: The final step in Daniel's journey, moving him from "Reactive" to "Predictive."

   </body></html>
  

