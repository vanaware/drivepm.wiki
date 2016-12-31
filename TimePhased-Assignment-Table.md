
Holds information about Assignment TimeScaleValue Object as described in [TimeScaleValue Object at Project 2013 VBA reference](https://msdn.microsoft.com/en-us/library/office/ff866515.aspx)   

| Spreadsheet                     | Project                     | Readonly | Technical Documentation                                                                                  |
|---------------------------------|-----------------------------|----------|----------------------------------------------------------------------------------------------------------|
|Task UUID (pjTaskText30)         | Task.Text30                 | No       | [Task.Text30 Property](https://msdn.microsoft.com/en-us/library/office/ff866145.aspx)                    |
|Resource UUID (pjResourceText30) | ResourceText30              | No       | [Resource.Text30 Property](https://msdn.microsoft.com/en-us/library/office/ff861431.aspx)                |
|pjTaskName                       | Task.Name                   | Yes      | [Task.Name Property](https://msdn.microsoft.com/en-us/library/office/ff861965.aspx)                      |
|pjResourceName                   | Resource.Name               | Yes      | [Resource.Name Property](https://msdn.microsoft.com/en-us/library/office/ff867215.aspx)                  |
|StartDate                        | TimeScaleValue.StartDate    | No       | [TimeScaleValue.StartDate Property](https://msdn.microsoft.com/en-us/library/office/ff868137.aspx)       |
|EndDate                          | TimeScaleValue.EndDate      | No       | [TimeScaleValue.EndDate Property](https://msdn.microsoft.com/en-us/library/office/ff867588.aspx)         |
|Index                            | TimeScaleValue.Index        | Yes      | [TimeScaleValue.Index Property](https://msdn.microsoft.com/en-us/library/office/ff867699.aspx)           |
|Type                             | TimeScaleData.Type          | Yes      | [PjAssignmentTimescaledData Enumeration](https://msdn.microsoft.com/en-us/library/office/ff866800.aspx)  [Assignment.TimeScaleData Method](https://msdn.microsoft.com/en-us/library/office/ff868163.aspx) |
|TimeScaleUnit                    | TimeScaleData.TimeScaleUnit | Yes      | [PjTimescaleUnit Enumeration](https://msdn.microsoft.com/en-us/library/office/ff861160.aspx) [Assignment.TimeScaleData Method](https://msdn.microsoft.com/en-us/library/office/ff868163.aspx) |
|Value                            | TimeScaleValue.Value        | No       | [TimeScaleValue.Value Property](https://msdn.microsoft.com/en-us/library/office/ff861989.aspx)               |

Information of TimeScaleValue is acquired using Assignment.TimeScaleData Method as described in [Assignment.TimeScaleData Method at Project 2013 VBA reference](https://msdn.microsoft.com/en-us/library/office/ff868163.aspx).    

Parameters used within [Assignment.TimeScaleData Method](https://msdn.microsoft.com/en-us/library/office/ff868163.aspx) are:    

| Name                     | Description                                    |
|--------------------------|------------------------------------------------|
| StartDate                | Using value of ProjectSummaryTask.start        |
| EndDate                  | Using value of ProjectSummaryTask.Finish       |
| Type                     | As listed bellow                               |
| TimeScaleUnit            | PjTimescaleUnit.pjTimescaleMonths = 2 (Months) |
| Count                    | Default value of 1                             |

Currently only the following [PjAssignmentTimescaledData types](https://msdn.microsoft.com/en-us/library/office/ff866800.aspx) are used:   

| Enumeration Name                         | Number   |
|------------------------------------------|----------|
| pjAssignmentTimescaledWork               | 8        |
| pjAssignmentTimescaledActualWork         | 10       |
| pjAssignmentTimescaledBaselineWork       | 16       |
| pjAssignmentTimescaledBudgetWork         | 669      |
| pjAssignmentTimescaledBaselineBudgetWork | 673      |
| pjAssignmentTimescaledCost               | 26       |
| pjAssignmentTimescaledActualCost         | 28       |
| pjAssignmentTimescaledBaselineCost       | 32       |
| pjAssignmentTimescaledBudgetCost         | 670      |
| pjAssignmentTimescaledBaselineBudgetCost | 674      |

