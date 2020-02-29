# Plan for the Albuquerque Coordinated Resource Guide

[Documentation](#documentation)<br>
[Phase 1](#p1)
- [Project Management](#management_p1)
- [Environment Setup and Development Process](#env_p1)
- [Printable sheet/card](#card_p1)
- [Import Data Into Wordpress](#impord_data_p1)
- [Improve Data Display](#data_display_p1)
- [Improve Navigation](#navigation_p1)

[Phase 2](#p2)
- [Data Cleanup](#data_cleanup_p2)
- [Improve Data Entry](#data_entry_p2)
- [Improve Collaboration](#collaboration_p2)
- [Improve User Experience](#ux_p2)
- [Collect Search Queries](#save_queries_p3)

[Phase 3](#p3)
- [Deploy Data Entry](#deploy_data_entry_p3)
- [Deploy Clean Data](#deploy_clean_data_p3)
- [Deploy Improved Collaboration](#collaboration_p3)

[Phase 4](#p4)
- [Filters and Portals](#portals_p4)
- [Search Analytics](#search_analytics_p4)
- [Website packaging](#name=packaging_p4)

**Even though tasks are ordered and in phases, they may be done out of order if they are not dependent.**

## Documentation <a name="documentation"></a>
In completing each task, document the following:
- How the task was accomplished.
- What decisions had to be made, and how you made them. (consensus, extensive literature search, went with your gut  etc.)
- How to manage/alter the work product, e.g. how to start/stop jobs, where configs are stored etc.
- Parts of the task that are blocked or left undone.
- Additional tasks which you discovered you needed to do.
## Phase 1 <a name="p1"></a>
### Project Management <a name="management_p1"></a>
- [Set up boards and pages in Github for documentation, work tracking and Guidelines.](https://github.com/cfa-nm/ABQCRG/issues/1)
- Onboard developers. Notify them via Slack. Give permissions to interested developers.
- Access dev environment for publishing Wordpress site during development. Give interested developers appropriate level of access.
- Acquire place to collaborate on diagrams.
### Environment Setup <a name="env_p1"></a>
- Make the development wordpress site resemble production.
- Get Wordpress configs and pages into github.
- Determine how to deploy from github into Wordpress site, and how to roll back.
- Determine how to set up Wordpress and Git on a local machine to allow pulling from Github and testing locally.
### Printable sheet/card <a name="card_p1"></a>
- Make sheet with shortcut information more friendly, so it can be printed directly from Google Sheets.
- Review with card users.
### Import Data Into Wordpress<a name="import_data_p1"></a>
Don't worry about data cleanup/normalization, yet.
- Create tables in wordpress that mirror google sheets.
- Create job to periodically import data from google sheets into table.
- Display tabular directly from database table instead of Google Sheets.
- Display map data directly from database table instead of Google Sheets.
### Improve Data Display <a name="data_display_p1"></a>
- Make tables look better on mobile (at least so you don't have to scroll to the right)
- Get feedback from users, and review with Kevin.
- If acceptable, deploy to production.
### Improve Navigation <a name="navigation_p1"></a>
- Define & document hierarchical structure for navigation, based on current site layout.
- Create Mobile friendly navigation menu.
- Have relevant listings automatically appear when navigating to certain menu items.
- Add search bar.
- Add google site search.
- Give site search ability to find and list pages and/or entries.
- Get feedback from users, and review with Kevin.
- If acceptable, deploy to production.
## Phase 2 <a name="p2"></a>
### Data Cleanup <a name="data_cleanup_p2"></a>
In this phase we are not using the cleaned up data, just setting it up.
- Examine data. Agree on new data schema.
- Create tables for new schema.
- Identify regular expressions that might extract data required for data cleanup.
- Determine methods for checking completeness of regular expressions. e.g. find entries that have the words "open" or "hours" but don't match any of the hours regular expressions.
- Investigate until most cases are caught, to our satisfaction.
- Create a manually run job that can import most data into new tables, and identify cases that require manual intervention.
- Import (in development environment) data for tables and maps from cleaned data tables.
### Improve Data Entry <a name="data_entry_p2"></a>
- Create admin consul or other method to enter data directly into new tables.
- Review with Kevin and get feedback.
### Improve Collaboration <a name="collaboration_p2"></a>
- Add fake test users to the system.
- Determine how to categorize items, to allow superusers to only edit certain categories of items, based on their expertise.
- Create a task queue, that can be populated, by superusers with simple data update tasks, which can then be assigned to users.
- Create workflow that pushes completed tasks to superusers for review and approval.
- Test superuser ability to edit data directly, and the ability of regular users to complete tasks.
- Get feedback from potential collaborators and review with Kevin.
### Improve User Experience <a name="ux_p2"></a>
- Review navigation and data display with more users, and get feedback.
- Create new design to address issues.
- Get feedback users, and review with Kevin.
- If acceptable, deploy to production.
### Collect Search Queries <a name="save_queries_p2"></a>
- Determine requirements for storing search queries. E.g. Do not store for more than a month, filter queries containing certain terms or matching certain regular expressions.
- Begin saving search queries in a database.
## Phase 3 <a name="p3"></a>
### Deploy Data Entry <a name="deploy_data_entry_p3"></a>
- Iterate on data entry design util acceptable to Kevin.
- Get feedback from potential collaborators, and review with Kevin.
- Deploy to production
### Deploy Clean Data <a name="deploy_clean_data_p3"></a>
- Run job to import cleaned data
- Handle entries that require manual import
- Begin using new data entry instead of google sheets.
### Deploy Improved Collaboration <a name="collaboration_p3"></a>
- Deploy task queue system.
- Add collaborators to system.
## Phase 4 <a name="p4"></a>
### Filters and Portals <a name="portals_p4"></a>
Begin creating data filters that would be of use to specific groups of people, such as veterans.
- Collect a few use cases for portal filters.
- Determine requirements for portal filters. E.g. Besides filters, consider different directory orderings/priority metrics.
### Search Analytics <a name="search_analytics_p4"></a>
Analyze search results to look for site improvements.
### Website packaging <a name="packaging_p4"></a>
Create "packaged" website that can be reused across cities and use-cases.