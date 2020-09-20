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



 


