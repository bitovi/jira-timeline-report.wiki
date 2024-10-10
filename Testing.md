
## Scenario 1

[PAGE](https://timeline-report-staging.bitovi-jira.com/?jql=type+%3D+Milestone&loadChildren=true&primaryIssueType=Initiative&groupBy=parent&secondaryReportType=status&timingCalculations=Epic%3AchildrenOnly%2CStory%3AparentOnly&showPercentComplete=true) tests:

- Loading children
- Start/Due dates
- Percent complete
- Custom timing calculation
- Group by parent
- Epic status

<img width="1300" alt="Jira_Timeline_Report" src="https://github.com/user-attachments/assets/f5d6c413-333e-48b6-899c-ede52fb5b58d">


## Percent Complete calculated from Estimate

The query (in bitovi-training) is `issue = IMP-2`

Set the following:

- Sprint Length: 20
- Velocity Per Sprint: 10
- Tracks: 2

![image](https://github.com/user-attachments/assets/b504a269-dca5-4eb6-b557-b73e19baffd8)


Click the % complete icon, it should be 51 days:

![image](https://github.com/user-attachments/assets/14bfadf5-c0d0-481d-989b-d93a94a953aa)
