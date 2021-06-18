# Databricks notebook source
### Databricks Syntax Rules 


In this notebook, the current default syntax for writing databricks code are noted. </br>
This notebook consists of the chapters: 
- <b>Notebook</b>: explains the syntax and structure rules on a notebook level 
- <b>Brick</b>: explains the syntax and structure on a brick level 
- <b>Code</b>: explains variable naming rules and other code related best practice
- <b>General notes</b> : Some notes 

## Notebook 
Start the notebook name with the default code it is in, followed by an underscore. 

>For example :   
  "P_this python notebook" ,  
  "SQL_this SQL notebook"  

A notebook starts with the bricks: 
0. The title explaining the notebook   
< 0.1 a try with library imports for jobs if errors occur due to library latency > 
1. All imports 
2. Run notebook containing User Defined Functions,set optional global/DTAP mount variables 
2. Get arguments (create widgets and get (and transform) the arguments)
3. Set variables for the rest of the code 

After these bricks, the setup of code is explained in the next section.
## Brick

Each brick has a title which, in a few words, explains what it does. During development, it is allowed to put the title in the comment section in the brick. <br/> 
Also, each brick starts with a comment section, as defined below. 

The comment section is written between two lines of comment characters. <br/>
- For sql this would look like : ----------------- <br/>
- For python this would look like : \#\#\#\#\#\#\#\# <br/>

Within the comment section the following elements are expected: 
0. Short description of the brick
1. The library imports used <br/>
  *This way, the brick could be run separately by simply uncommenting the library imports*
2. Possibly improvements for the brick, preceded by a "TODO" <br/>
  *This way, a search can be performed for TODO's*
3. Assumptions made in the development process

Start the code section of the brick with the variable(s) to set. <br/> 
Make sure your code is proficiently commented on, such that anyone that did not write the code can quickly understand what's happening. 

Optionally, the brick ends with another comment line under which a weird/frequent/difficult error is stated together with the way to solve it 
## Code 


### Variables
  
Variables are typed in camelCase, starting with lower case (dromidaryCase) , with the first argument containing the variable type.   

|  type | prefix |variable  |  
|---|--|---|
| dictionairy  |dict|  dictTheName |
| Tuple  |t| tTheName  | 
|  List |l| lTheName  |
| matrix |m| mTheName |
| | ||
|int|i|iTheName|
|String|s|sTheName |
|Boolean|b|bTheName |
|SecretKey|sk|skObject|
|datetimestamp|dt|dtTheName |
|double|d|dTheName|
||||
|dataframe|df|dfTheName|
|view|V_|V_dfTheName|
|Global view|GV_|GV_dfTheName|

  <br/>

  
### Functions  
  
Functions are typed in CamelCase, starting with upper case (UpperCamelCase), with the first argument containing a verb.   
For example: 
- GetObject, if you are retrieving something 
- SetObject, if you are setting something 
- CreateObject, if you are creating something 
  
In general, if a block of code (3+ lines) is used more than 3 times then create a function for it.
  
Functions go where? 
  -> In another notebook called P/SQL/R: Functions ? 
  run function notebook in notebook using run: ??

### General 
 
*Try to avoid the use of Pandas dataframes.* <br/>
They are not made to be used by clusters and therefore cannot be manipulated in parallel. <br/>
*Syntax for loops: for item in itemlist*
  
  <b> camel Case e.d.  
    https://en.wikipedia.org/wiki/Camel_case

## Table syntax

<b> Table Names 
  
stage: keep the name as in source with sourceDatabase Prefix  
DWH: DIM of Fact Prefixs; translate/re-capitalise to DimFactTheName before writting to Sink
  
  
<b> Column Names
  
Remove all spacing ,if spacing is pressent use the \`\` to prevent errors (under the \~ )

## General notes 

This notebook is a guideline not a rulebook, deviate as you see fit \ necessary <br/>
Add suggestions if the naming convention gets you into trouble coding <br/>

