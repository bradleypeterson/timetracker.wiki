# Time Tracker Database schema

Here is information about the database and how it works.

[Entity Framework Core](Entity-Framework)  
[Table Meanings and Info]()


# Tables

## Courses 

| PK | Name | Data Type | N | Description / Attributes |
| --- | --- | --- | --- | --- |
| PK | courseID | Int | | Identity / Auto Increment column |
| FK | instructorID | Int | | User ID |
| FK | courseName | nvarchar(50) | | Course Name |
| | description | nvarchar(MAX) | N | Course Description |
| | isActive | bit | | Active Course |

## Eval 

| PK | Name | Data Type | N | Description / Attributes |
| --- | --- | --- | --- | --- |
| PK | evalID | Int | | Evaluation ID |
| FK | userID | Int | | User ID |
| FK | groupID | Int | | Group ID |
| FK | evalTemplateID | Int | | Evaluation Template ID |
| | number | Int | N | Evaluation Number |
| | isComplete | Bool | | Is/IsNot Complete |

## EvalTemplate 

| PK | Name | Data Type | N | Description / Attributes |
| --- | --- | --- | --- | --- |
| PK | evalTemplateID | Int | | Evaluation Template ID |
| FK | userID | Int | | User ID |
| | templateName | Type | | Evaluation Template Name |


## EvalResponse 

| PK | Name | Data Type | N | Description / Attributes |
| --- | --- | --- | --- | --- |
| PK | evalResponseID | Int | | Evaluation Response ID |
| FK | evalID | Inst | | Evaluation ID |
| FK | evalTemplateQuestionID | Int | | Evaluation Template Question ID |
| FK | userID | Int | | User ID |

## EvalTemplateQuestion 

| PK | Name | Data Type | N | Description / Attributes |
| --- | --- | --- | --- | --- |
| PK | evalTemplateQuestionID | Int | | Evaluation Template Question ID |
| FK | evalTemplateID | Int | | Evaluation Template ID |
| FK | evalTemplatQuestionCategoryID | Int | | Evaluation Template Question Category ID |
| | questionType | Type | N | Question Type |
| | questionText | Type | N | Question Body |
| | number | Int | N | Number |  

## EvalTemplateQuestionCategory 

| PK | Name | Data Type | N | Description / Attributes |
| --- | --- | --- | --- | --- |
| PK | evalTemplateQuestionCategoryID | Int | | Eval Template Question Category ID |
| FK | evalTemplateID | Int | | Evaluation Template ID
| | categoryName | Type | N | Question Category |


## Group 

| PK | Name | Data Type | N | Description / Attributes |
| --- | --- | --- | --- | --- |
| PK | groupID | Int | | Group ID |
| FK | projectID | Int | | Project ID |
| FK | evalID | Int | N | Evaluation ID |
| | groupName | Type | | Group Name |

## Project

| PK | Name | Data Type | N | Description / Attributes |
| --- | --- | --- | --- | --- |
| PK | projectID | Int | | Project ID |
| FK | courseID | Int | | Course ID |
| | projectName | Type | | Name of the Project |
| | description | Type | N | Description of the Project |
| | isActive | Bool | | Active/Inactive Project |

## Users 

| PK | Name | Data Type | N | Description / Attributes |
| --- | --- | --- | --- | --- |
| PK | userID | Int | | User ID |
| | username | Type | | Name of the User Account |
| | password | Type | | Users' Password |
| | firstName | Type | N | Users' First Name |
| | lastName | Type | N | Users' Last Name |
| | type | char | | User Account Type: U, A, I |
| | isActive | Bool | | Active/Inactive User |

## TimeCard 

| PK | Name | Data Type | N | Description / Attributes |
| --- | --- | --- | --- | --- |
| PK | timeID | Int | | Timecard ID |
| FK | userID | Int | | User ID |
| FK | groupID | Int | | Group ID |
| | timeIn | DATETIME | | Time In Timestamp |
| | timeOut | DATETIME | N | Time Out Timestamp |
| | description | Type | N | Description of work |
| | isEdited | Bool | | Timecard is edited after stamp |

## UserCourses 

| PK | Name | Data Type | N | Description / Attributes |
| --- | --- | --- | --- | --- |
| PK | uCourseID | Int | | User Course ID |
| FK | userID | Int | | User ID |
| FK | courseID | Int | | Course ID |

## UserGroups 

| PK | Name | Data Type | N | Description / Attributes |
| --- | --- | --- | --- | --- |
| PK | uGroupID | Int | | User Group ID |
| FK | userID | Int | | User ID |
| FK | groupID | Int | | Group ID | 



[TimeTracker ERD]()
![timeCatsDatabaseERD](https://user-images.githubusercontent.com/46585509/79405848-b5a8b600-7f52-11ea-9c3b-8eca0397f52f.PNG)  