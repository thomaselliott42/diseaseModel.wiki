# Systems 

* [People](https://github.com/obliviousmonkey1/diseaseModel/wiki/Systems#people) [] -> class of people and all their functions are 
* City [constants, People] -> class of city which contains people
* City connections [City] -> weighted graph
* Disease main [City , Constants, Visualise data] -> simulation takes place 
* Constants [] -> generates the data for a disease 
* Visualise data [] -> generates a graph of the simulation 
* Events [Constants] -> generates random events based on constants that can effect a person, city or have a worldwide effect 

# People 

This file contains the structure of people and their attributes which is used to simulates a person.

Depending on the type of disease immunity be constant or slowly decay over time 

## Variables;
A list of variables ,that are contained within person.py, this contains the name of the variable for reference and its initial value , as well as some further dialogue about how a variable is used if required.

### Strings:
> * firstName -> A string which is randomly generated using an imported module : names , names.get_first_name()
> * lastName -> A string which is randomly generated using an imported module : names , names.get_last_name()
> * birthPlace -> A string which is decided based on the city which is currently being populated, if a person moves to a different city this 
>                  tag will change to the city they have just entered
> * bloodType -> A string which is randomly decided out of the available blood types , ['A','B','O']

### Integers:
> * age -> A integer between 1 and 100
> * daysWithoutGettingInfected -> 0
> * daysTravelled -> 0 , Keeps track of days travelled to make sure that they get to city x in the number of days that it takes
> * incubationDays -> 0 , Keeps track of the number of days that a person has been in the incubation stage 
> * contagiousDays -> 0  , Keeps track of the number of days that a person has been in the contagious stage 
> * immunityAmount -> 0 or -1, if set to -1 at the start when a person recovers from the disease they will be immune forever and it will not  > get weaker over time 

### Floating point numbers:
> * [overallHealthiness](https://github.com/obliviousmonkey1/diseaseModel/wiki/Formulas#general-healthinesscurrent-formula)
> * extrovert -> A float between 0 and 1, that determines how socially interactive a person is 

### Booleans (true or false):
> * alive -> True 
> * hasHadDisease -> False
> * infected -> False
> * incubating -> False
> * contagious -> False
> * immunity -> False
> * firstInfected -> False

## Functions ;
* displayInformation
* getInfected
* getImmunity
* chanceOfDying
* chanceOfMoving
* newDay

### displayInformation:
> * This function displays all of the data about an object of the person class

### getInfected:
> Changes the value of variables;
> * isInfected : False -> True 
> * isIncubating : False -> True  
> * incubationDays : 0 -> +1
> * daysWithoutGettingInfected : 0 -> 0

### getImmunity:
> Called once someone has gotten rid of the disease, and based on different variables will increase or decrease the percentage of immunity
> Changes the value of these variable;
> * [immunityAmmount](https://github.com/obliviousmonkey1/diseaseModel/wiki/Formulas#immunity-chancecurrent-formula) 
> * isInfected : True -> False
> * daysWithoutGettingInfected : 0 -> +1

# Events

* Lockdown 
* Mutations -> randomly selected variables from the constants, get re-rolled 
