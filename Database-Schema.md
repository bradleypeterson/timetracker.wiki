# Time Tracker Database schema

Here is information about the database and how it works.

[Entity Framework Core](Entity-Framework)  
[Table Meanings and Info](Tables)

# Tables
* TimeCard System 
  * [Courses](#Courses)
  * [Group](#Group)
  * [Project](#Project)
  * [TimeCard](#TimeCard)
  * [User](#User)
  * [UserCourse](#UserCourse)
  * [UserGroup](#UserGroup)

* Evaluation System
  * [Eval](#Eval)
  * [EvalResponse](#EvalResponse)
  * [EvalTemplate](#EvalTemplate)
  * [EvalTemplateQuestion](#EvalTemplateQuestion)
  * [EvalTemplateQuestionCategory](#EvalTemplateQuestionCategory)

## Courses 

| PK | Name | Data Type | N | Description / Attributes |
| --- | --- | --- | --- | --- |
| PK | courseID | Int | | Identity / Auto Increment column |
| FK | instructorID | Int | | User ID |
| FK | courseName | Nvarchar(50) | | Course Name |
| | description | Nvarchar(MAX) | N | Course Description |
| | isActive | Bit | | Active Course |

## Eval 

| PK | Name | Data Type | N | Description / Attributes |
| --- | --- | --- | --- | --- |
| PK | evalID | Int | | Identity / Auto Increment column |
| FK | userID | Int | | User ID |
| FK | groupID | Int | | Group ID |
| FK | evalTemplateID | Int | | Evaluation Template ID |
| | number | Int | N | Evaluation Number |
| | isComplete | Bit | | Is/IsNot Complete, default: 0 |

## EvalTemplate 

| PK | Name | Data Type | N | Description / Attributes |
| --- | --- | --- | --- | --- |
| PK | evalTemplateID | Int | | Identity / Auto Increment column |
| FK | userID | Int | | User ID |
| | templateName | Varchar(50) | N | Evaluation Template Name |

## EvalResponse 

| PK | Name | Data Type | N | Description / Attributes |
| --- | --- | --- | --- | --- |
| PK | evalResponseID | Int | | Identity / Auto Increment column |
| FK | evalID | Inst | | Evaluation ID |
| FK | evalTemplateQuestionID | Int | | Evaluation Template Question ID |
| FK | userID | Int | | User ID |

## EvalTemplateQuestion 

| PK | Name | Data Type | N | Description / Attributes |
| --- | --- | --- | --- | --- |
| PK | evalTemplateQuestionID | Int | | Identity / Auto Increment column |
| FK | evalTemplateID | Int | | Evaluation Template ID |
| FK | evalTemplatQuestionCategoryID | Int | | Evaluation Template Question Category ID |
| | questionType | Varchar(50) | N | Question Type |
| | questionText | Varchar(MAX) | N | Question Body |
| | number | Int | N | Number |  

## EvalTemplateQuestionCategory 

| PK | Name | Data Type | N | Description / Attributes |
| --- | --- | --- | --- | --- |
| PK | evalTemplateQuestionCategoryID | Int | | Identity / Auto Increment column |
| FK | evalTemplateID | Int | | Evaluation Template ID
| | categoryName | Varchar(50) | N | Question Category |


## Group 

| PK | Name | Data Type | N | Description / Attributes |
| --- | --- | --- | --- | --- |
| PK | groupID | Int | | Identity / Auto Increment column |
| FK | projectID | Int | | Project ID |
| FK | evalID | Int | N | Evaluation ID |
| | groupName | Varchar(50) | N | Group Name |

## Project

| PK | Name | Data Type | N | Description / Attributes |
| --- | --- | --- | --- | --- |
| PK | projectID | Int | | Identity / Auto Increment column |
| FK | courseID | Int | | Course ID |
| | projectName | Varchar(50) | N | Name of the Project |
| | description | Varchar(MAX) | N | Description of the Project |
| | isActive | Bit | | Active/Inactive Project, default: 1 |

## Users 

| PK | Name | Data Type | N | Description / Attributes |
| --- | --- | --- | --- | --- |
| PK | userID | Int | | Identity / Auto Increment column |
| | username | Varchar(50) | | Name of the User Account |
| | password | Varchar(255) | | Users' Password |
| | firstName | Varchar(50) | N | Users' First Name |
| | lastName | Varchar(50) | N | Users' Last Name |
| | type | Char | | User Account Type: U, A, I |
| | isActive | Bit | | Active/Inactive User, default: 1 |

## TimeCard 

| PK | Name | Data Type | N | Description / Attributes |
| --- | --- | --- | --- | --- |
| PK | timeID | Int | | Identity / Auto Increment column |
| FK | userID | Int | | User ID |
| FK | groupID | Int | | Group ID |
| | timeIn | Datetime | | Time In Timestamp |
| | timeOut | Datetime | N | Time Out Timestamp |
| | description | Varchar(MAX) | N | Description of work |
| | isEdited | Bit | | Timecard is edited after stamp, default: 0 |

## UserCourses 

| PK | Name | Data Type | N | Description / Attributes |
| --- | --- | --- | --- | --- |
| PK | uCourseID | Int | | Identity / Auto Increment column |
| FK | userID | Int | | User ID |
| FK | courseID | Int | | Course ID |

## UserGroups 

| PK | Name | Data Type | N | Description / Attributes |
| --- | --- | --- | --- | --- |
| PK | uGroupID | Int | | Identity / Auto Increment column |
| FK | userID | Int | | User ID |
| FK | groupID | Int | | Group ID | 



[TimeTracker ERD]()
![timeCatsDatabaseERD](https://user-images.githubusercontent.com/46585509/79405848-b5a8b600-7f52-11ea-9c3b-8eca0397f52f.PNG)  