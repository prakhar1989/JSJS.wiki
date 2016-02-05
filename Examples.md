## 99 bottles of beer
```scala
def ninetyNineBottles (): unit = {
   val toString(x:num) : string = {
      if (num == 0)
      then { "No More"; }
      else { num.toString(); }
   }

   val ninetyNine (x:num) : unit = {
      if(x==0)
      then {
         println( "No more bottles of beer on the wall, no more bottles of beer." );
         println( "Go to the store and buy some more, 99 bottles of beer on the wall." );   
      } 
      else {
         println( num.toString() ^ "bottle of beer on the wall, " ^ num.toString() ^  bottle of beer." );
         println( "Take one down and pass it around, " ^ (num - 1).toString() ^  bottle of beer on the wall." );
         nintetyNine(x-1);
      }
   }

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