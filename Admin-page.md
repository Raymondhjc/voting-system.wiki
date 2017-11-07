# Contents
1. [brief](#brief)
2. [functionality](#functionality)

## Brief
The role of administrator plays three parts:

1.Add a new election

2.View all the elections and the status (whether proceeding or closed). Change status of the election.

3.Designate scanners and inspectors for an election.

## Functionality
### Add New Election
#### Description
Since the scanner could only store static images, the administrator need to manually input the structured data of a ballot. The "add election" page integrate the functionality to set up a new election with several steps.
#### ballot structure definition
```
{
    "electionName":"Sample_Election",
    "startDate":"10/01/2017",
    "endDate":"11/01/2017",
    "sections": [
        {
            "id": "0000100",
            "name": "sample_question_1",
            "choiceType": "multi",
            "options": [
                "option_A",
                "option_B"
            ]
        },
        {
            "id": "0000101",
            "name": "sample_question_2",
            "choiceType": "single",
            "options": [
                "option_A",
                "option_B",
                "option_C"
            ]
        }
    ]
}
```
### View Election
#### description
The administrator can view all the elections. The Module also provides filtering and sorting. To view details, click on a election in the table to see detailed informations.
#### Election Structure Definition
```
{
    "id":"A123",
    "name":"example_election_1",
    "startDate":"11/01/2017",
    "endDate":"11/03/2017",
    "count":1000,
    "status":"open"
}
```

