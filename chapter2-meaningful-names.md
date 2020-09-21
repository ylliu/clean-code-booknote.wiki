## Meaningful Names
### Use Intention-Revealing Names
+ The name should tell you why it exist,what it does,and how it is used.
  >int d; //elapsed time in days  
  
  The name d reveals nothing.    
  >int elapsedTimeInDays;
   int fileAgeInDays;

  what purpose of this code?   
  ```java
  public List<int[]> getThem() {
  List<int[]> list1 = new ArrayList<int[]>();
  for (int[] x : theList)
  if (x[0] == 4)
  list1.add(x);
  return list1;
  }
  ```
  ```java
  public List<int[]> getFlaggedCells() {
  List<int[]> flaggedCells = new ArrayList<int[]>();
  for (int[] cell : gameBoard)
  if (cell[STATUS_VALUE] == FLAGGED)
  flaggedCells.add(cell);
  return flaggedCells;
  }
  ```
  ```java
  public List<Cell> getFlaggedCells() {
  List<Cell> flaggedCells = new ArrayList<Cell>();
  for (Cell cell : gameBoard)
  if (cell.isFlagged())
  flaggedCells.add(cell);
  return flaggedCells;
  }
  ```
### Avoid Disinformation
We should avoid words whose entrenched meanings vary from our intended meaning
Make Meadningful Distinctions     
Bad case    
**Number-series naming**    
a1,a3,...aN     
```java
  public static void copyChars(char a1[], char a2[]) {
    for (int i = 0; i < a1.length; i++) {
    a2[i] = a1[i];
    }
  }
```
This function reads much better when `source` and `destination` are used for the argument names.     
**Noise words are another meaningless distinction**
`Product`,`ProductInfo`,`ProductData`,`Info` and `Data` are indistinct noise words like `a`,`an`,and `the`.
`Customer` and `CustomerObject`   
`moneyAmount` and `money`    
`accountData` and `account`   
`theMessage` and `Message`    
### Use Pronounceable Names    
`genymdhms` walked around saying “gen why emm dee aich emm ess”    
Compare    
```java
class DtaRcrd102 {
private Date genymdhms;
private Date modymdhms;
private final String pszqint = "102";
/* ... */
};
```
to
```java
class Customer {
private Date generationTimestamp;
private Date modificationTimestamp;;
private final String recordId = "102";
/* ... */
};
```
### Use Searchable Names
Single-letter names and numberic constants have a particular problems in that they are not easy to locate acorss a body of text.
`MAX_CLASSES_PER_STUDENT` is much better than `7`    
Compare    
```java
for (int j=0; j<34; j++) {
s += (t[j]*4)/5;
}
```
to
```java
int realDaysPerIdealDay = 4;
const int WORK_DAYS_PER_WEEK = 5;
int sum = 0;
for (int j=0; j < NUMBER_OF_TASKS; j++) {
  int realTaskDays = taskEstimate[j] * realDaysPerIdealDay;
  int realTaskWeeks = (realdays / WORK_DAYS_PER_WEEK);
  sum += realTaskWeeks;
}
```
The intentionally named code makes for a longer function,but consider how much easier it will be to find `WORK_DAYS_PER_WEEK` than to find all the places where 5 was used. 
### Avoid Encodings
Encoded names are seldom pronounceable and are easy to mis-type.    
**Hungarian Notation**    
前缀[Prefix]      
p－指针    
rg－集合   
c－计数器   
h－句柄    
In modern languages we have much richer type systems, and the compilers remember and enforce the types.    
**Member Prefixes**   
You don't need to prefix member variables with m_ anymore.    
Compare
```java
public class Part {
  private String m_dsc; // The textual description
  void setName(String name) {
  m_dsc = name;
  }
}
```
to
```java
public class Part {
  String description;
  void setDescription(String description) {
  this.description = description;
  }
}
```
### Avoid Mental Mapping
In most other contexts a single-letter name is a poor choice; it’s just a place
holder that the reader must mentally map to the actual concept. There can be no worse reason for using the name c than because a and b were already taken.
One difference between a smart programmer and a professional programmer is that the professional programmer understands that clarity is king. 
### Class Names
Classes and objects should have noun or noun phrase names like `Customer`, `WikiPage`,
`Account`, and `AddressParser`. Avoid words like `Manager`, `Processor`, `Data`, or `Info` in the nameof a class. A class name should not be a verb.
### Method Names
Methods should have verb or verb phrase names like `postPayment`,`deletePage`,or `save`.Accessors,mutators,and predicates should be named for their value and prefixed with `get`,`set`,and `is`.
```java
  string name = employee.getName();
  customer.setName("mike");
  if(paycheck.isPosted()) ...
```
### Don't be cute
`DeleteItems` is a better name than `HolyHandGrenade`.    
Say what you mean.Mean what you say.    
### Pick One Word per Concept.
Pick one word for one abstract concept and stick with it.    
It's confusing to have `fetch`,`retrieve`,and `get`.
Likewise,it's confusing to have a `controller` and `manager` and a `driver` in the same code base.  
A consistent lexicon is a great boon to the programmer who must use you code.  
### Don't Pun
Now let’s say we are writing a
new class that has a method that puts its single parameter into a collection. Should we call
this method `add`? It might seem consistent because we have so many other add methods,
but in this case, the semantics are different, so we should use a name like `insert` or `append`
instead. To call the new method add would be a pun.
### Use solution Domain Names
Go ahead and use computer science (CS) terms, algorithm names, pattern names, math terms, and so forth.
The name AccountVisitor means a great deal to a programmer who is familiar with
the VISITOR pattern. What programmer would not know what a JobQueue was?
### Use Problem Domain Names   
The code that has more to do with problem domain concepts
should have names drawn from the problem domain.

### Adding meaningful Names
Imagine that you have variables named `firstName`, `lastName`, `street`, `houseNumber`, `city`,
`state`, and `zipcode`. Taken together it’s pretty clear that they form an address. But what if
you just saw the `state` variable being used alone in a method? Would you automatically
infer that it was part of an address?
You can add context by using prefixes: `addrFirstName`, `addrLastName`, `addrState`, and so
on. At least readers will understand that these variables are part of a larger structure. Of
course, a better solution is to create a class named `Address`. Then, even the compiler knows
that the variables belong to a bigger concept.
```
#include <iostream>
#include <string>
using namespace std;
void printGuessStatistics(char candidate, int count) {
	string number;
	string verb;
	string pluralModifier;
	if (count == 0) {
		number = "no";
		verb = "are";
		pluralModifier = "s";
	} else if (count == 1) {
		number = "1";
		verb = "is";
		pluralModifier = "";
	} else {
		number = to_string(count);
		verb = "are";
		pluralModifier = "s";
	}
	std::cout<<"There "<<verb<< " "<<number<<" "<<candidate<<pluralModifier<<std::endl;
}


int main ()
{
	printGuessStatistics('q',3);
    return 0;
}
```
to
```cpp
#include <iostream>
#include <string>
using namespace std;
class GuessStatisticsMessage
{
public:
	GuessStatisticsMessage(){};
	~GuessStatisticsMessage(){};
public:
	string make(char candidate, int count) {
		createPluralDependentMessageParts(count);	
		return "There "+verb +" "+number+" "+candidate+pluralModifier;  
	}
private:
	void thereAreNoLetters(){
		number = "no";
		verb = "are";
		pluralModifier = "s";
	} 
	void thereIsOneLetter(){
		number = "1";
		verb = "is";
		pluralModifier = "";
	}
	void thereAreManyLetters(int count){
		number = to_string(count);
		verb = "are";
		pluralModifier = "s";
	} 
	void createPluralDependentMessageParts(int count) {
		if (count == 0) {
			thereAreNoLetters();
		} else if (count == 1) {
			thereIsOneLetter();
		} else {
			thereAreManyLetters(count);
		}
	}
private:
	string number;
	string verb;
	string pluralModifier;

};


int main ()
{
	GuessStatisticsMessage guess_message;
	std::cout<<guess_message.make('t',10)<<std::endl;
    return 0;
}
```
### Don't Add Gratuitous Context
In an imaginary application called “Gas Station Deluxe,” it is a bad idea to prefix every
class with GSD. 
The names accountAddress and customerAddress are fine names for instances of the
class Address but could be poor names for classes. Address is a fine name for a class. If I
need to differentiate between MAC addresses, port addresses, and Web addresses, I might
consider PostalAddress, MAC, and URI. The resulting names are more precise, which is the
point of all naming


