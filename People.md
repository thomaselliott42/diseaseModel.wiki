This file contains the structure of people and their attributes which is used in order to make populations and spread the disease.

Depending on the type of disease we can have immunity be constant or slowly decay over time 

Variables;

> strings:
> * First name 
> * Last name 
> * birth place
> * blood type 

> integers:
> * age 
> * days without getting infected 

> floating point numbers:
> * overall health

> booleans (true or false):
> * alive 
> * socialness
> * has had infection 
> * infected 
> * incubating 
> * contagious
> * immunity
> * first infected 

### Functions ;
* displayInformation
* getInfected
* getImmunity
* chanceOfDying
* chanceOfMoving
* newDay


displayInformation:
This function displays all of the data about an object of the person class

getInfected:
Sets an object of the person class's:
isInfected -> True 
isIncubating -> True  
incubationDays -> +1
daysWithoutGettingInfected -> 0

