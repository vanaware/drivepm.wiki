The Project information that are syncronized so far with DrivEPM
# Project Table
Holds information about the Project Object as described in [Project Object at Project 2013 VBA reference](https://msdn.microsoft.com/en-us/library/office/ff864847.aspx)   


| Spreadsheet              | Project                   | Readonly | Technical Documentation                                                                                      |
|--------------------------|---------------------------|----------|--------------------------------------------------------------------------------------------------------------|
|ID (1)                    | ID                        | Yes      | [Project.ID Property](https://msdn.microsoft.com/en-us/library/office/ff867032.aspx)                         |
|UniqueID (1)              | UniqueID                  | Yes      | [Project.UniqueID Property](https://msdn.microsoft.com/en-us/library/office/ff866294.aspx)                   |
|FullName (1)              | FullName                  | Yes      | [Project.FullName Property](https://msdn.microsoft.com/en-us/library/office/ff866126.aspx)                   |
|Name (1)                  | Name                      | Yes      | [Project.Name Property](https://msdn.microsoft.com/en-us/library/office/ff865171.aspx)                       |
|Path (1)                  | Path                      | Yes      | [Project.Path Property](https://msdn.microsoft.com/en-us/library/office/ff863758.aspx)                       |
|CodeName (1)              | CodeName                  | Yes      | [Project.CodeName Property](https://msdn.microsoft.com/en-us/library/office/ff864376.aspx)                   |
|ProjectNotes              | ProjectNotes              | No       | [Project.ProjectNotes Property](https://msdn.microsoft.com/en-us/library/office/ff861734.aspx)               |
|StatusDate                | StatusDate                | No       | [Project.StatusDate Property](https://msdn.microsoft.com/en-us/library/office/ff862560.aspx)                 |
|ProjectStart              | ProjectStart              | No       | [Project.ProjectStart Property](https://msdn.microsoft.com/en-us/library/office/ff867428.aspx)               |
|CurrentDate               | CurrentDate               | No       | [Project.CurrentDate Property](https://msdn.microsoft.com/en-us/library/office/ff860386.aspx)                |
|CreationDate (1)          | CreationDate              | Yes      | [Project.CreationDate Property](https://msdn.microsoft.com/en-us/library/office/ff864277.aspx)               |
|ProjectFinish             | ProjectFinish             | No       | [Project.ProjectFinish Property](https://msdn.microsoft.com/en-us/library/office/ff868156.aspx)              |
|RevisionNumber (1)        | RevisionNumber            | Yes      | [Project.RevisionNumber Property](https://msdn.microsoft.com/en-us/library/office/ff860897.aspx)             |
|DisplayProjectSummaryTask | DisplayProjectSummaryTask | No       | [Project.DisplayProjectSummaryTask Property](https://msdn.microsoft.com/en-us/library/office/ff862927.aspx)  |
|YearLabelDisplay          | YearLabelDisplay          | No       | [Project.YearLabelDisplay Property](https://msdn.microsoft.com/en-us/library/office/ff866163.aspx)           |
|MonthLabelDisplay         | MonthLabelDisplay         | No       | [Project.MonthLabelDisplay Property](https://msdn.microsoft.com/en-us/library/office/ff867725.aspx)          |
|WeekLabelDisplay          | WeekLabelDisplay          | No       | [Project.WeekLabelDisplay Property](https://msdn.microsoft.com/en-us/library/office/ff867033.aspx)           |
|DayLabelDisplay           | DayLabelDisplay           | No       | [Project.DayLabelDisplay Property](https://msdn.microsoft.com/en-us/library/office/ff863992.aspx)            |
|HourLabelDisplay          | HourLabelDisplay          | No       | [Project.HourLabelDisplay Property](https://msdn.microsoft.com/en-us/library/office/ff864116.aspx)           |
|MinuteLabelDisplay        | MinuteLabelDisplay        | No       | [Project.MinuteLabelDisplay Property](https://msdn.microsoft.com/en-us/library/office/ff864542.aspx)         |
|WBSCodeGenerate           | WBSCodeGenerate           | No       | [Project.WBSCodeGenerate Property](https://msdn.microsoft.com/en-us/library/office/ff866564.aspx)            |
|WBSVerifyUniqueness       | WBSVerifyUniqueness       | No       | [Project.WBSVerifyUniqueness Property](https://msdn.microsoft.com/en-us/library/office/ff864047.aspx)        |
|DaysPerMonth              | DaysPerMonth              | No       | [Project.DaysPerMonth Property](https://msdn.microsoft.com/en-us/library/office/ff861375.aspx)               |
|HoursPerDay               | HoursPerDay               | No       | [Project.HoursPerDay Property](https://msdn.microsoft.com/en-us/library/office/ff861764.aspx)                |
|HoursPerWeek              | HoursPerWeek              | No       | [Project.HoursPerWeek Property](https://msdn.microsoft.com/en-us/library/office/ff867949.aspx)               |
|ScheduleFromStart         | ScheduleFromStart         | No       | [Project.ScheduleFromStart Property](https://msdn.microsoft.com/en-us/library/office/ff867530.aspx)          |

Notes  
(1) Project Identification that is read only will not be sincronized, it will just show from which file last sync occurred.