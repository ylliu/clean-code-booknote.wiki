### Meaningful Names
#### Use Intention-Revealing Names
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


