Welcome to the CS690-UpKeep wiki!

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

