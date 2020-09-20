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



