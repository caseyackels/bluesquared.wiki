## Field Mapping

Map From, are fields that are hard-coded into to the program. Available options are:

1. Title Name (Planner)
2. Job Name (Planner)
3. PO Number (Planner)
4. [[LabelConfig:Version]] (This is entered into EA)
5. Box Quantity (This is entered into EA)

If the field isn't editable, that only means that the person printing the labels cannot edit the field.
 
Because a job can have multiple labels (versions, names, etc); we need to be able to build _sets_.

Required by each label setup:

1. Job Number
2. Title Name
3. Job Name

> A set is tied to a Job Number. The end-user will select the job number, then will be presented with the set names to choose from. For instance, if you have two versions, and within one version you have two unique names; you will end up with 4 labels in a set.

1. Version 1
2. Version 2
 1. Version 2:Unique Name One
 1. Version 2:Unique Name Two

| Field                  | Editable? | Data  | Use Data From Set |Set Name|
-------------------------| ---------:|:-----:| -----------------:|-------:|
| Field 1 - Title Name   | No        |       | <set name>        | V2     |
| Field 2 - Job Name     | No        |       | <set name>        | V2     | 
| Field 3 - PO Number    | No        |       | <set name>        | V2     | 
| Field 4 - Version      | No        |       | <set name>        | V2     | 
| Field 5 - Box Quantity | No        | 50    | <set name>        | V2     | 

