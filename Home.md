# What is Data Mache? 

Data Mache is to data what papier-mache is to paper. 



# Programming Conventions 

## MSSQL Database Programming Conventions 

### Schemas 
* Schemas should be self-sufficient, containing all objects they need to function. 
* A schema should be able to still operate if it was moved from within a catalog containing multiple schemas to a stand-alone database containing a single schema. 

### Naming Conventions 
* Table and Column names in UPPER_SNAKE_CASE 
* Programming - variables, functions, procedures, etc - in lower_snake_case 

### Grammar 
* SQL statements conclude with a semi-colon; 
* Documentation sentences conclude with a period.

### Documentation 
* All objects created should have an extended property for MS_Description. 
* The first line should be a descriptive name for the object 
* Subsequent lines begin with two dashes -- the format for single line comments. 
* Where possible, the MS Description should reflect /* multiple-line commentary */ at the beginning of each script.

### Scripting 
* There should be one script for each object in the database 
* Every sql script should have a .sql suffix 
* Scripts should be named in the format 'ObjectSchema.ObjectName.ObjectType.sql' ( 'meta.INFO_SCHEMA_VIEWS.Table.sql' for example) 


