## 99 bottles of beer
```scala
def ninetyNineBottles (): unit = {
   val toStr(x:num) : string = {
      if (num == 0)
      then { "no More"; }
      else { String.toString(num); }
   }

   val ninetyNine (x:num) : unit = {
      if(x==0)
      then {
         println( "No more bottles of beer on the wall, no more bottles of beer." );
         println( "Go to the store and buy some more, 99 bottles of beer on the wall." );   
      } 
      else {
         println( toStr(num) ^ "bottle of beer on the wall, " ^ toStr(num) ^  " bottle of beer." );
         if(x==2)
         then {
            println( "Take one down and pass it around, " ^ toStr(num - 1) ^ " bottle of beer on the wall." );
            nintetyNine(x-1);
         }
         else{
            println( "Take one down and pass it around, " ^ toStr(num - 1) ^ " bottles of beer on the wall." );
            nintetyNine(x-1);
         }
      }
   }
```
   ninetyNine(99);
}
```

## GCD, using euclid's algorithm
```scala
def gcd (a:num, b:num):bool = {
   if(a==b) 
   then {a} 
   else {
      if(a>b)
      then { gcd((a-b),b); }
      else { gcd((b-a), a); }
   }
}
```