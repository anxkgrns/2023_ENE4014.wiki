# test case

## (1)
eval(TRUE); // true

eval(FALSE); // false

eval(NOT(TRUE)); // false

eval(NOT(FALSE)); // true

eval(ANDALSO(TRUE,TRUE)); //true

eval(ANDALSO(TRUE,FALSE)); // false

eval(ANDALSO(FALSE,FALSE)); // false

eval(ORELSE(TRUE,TRUE)); // true

eval(ORELSE(TRUE,FALSE)); // true

eval(ORELSE(FALSE,FALSE)); // false

eval(IMPLY(TRUE,TRUE)); // true

eval(IMPLY(TRUE,FALSE)); // false

eval(IMPLY(FALSE,TRUE)); // true

eval(IMPLY(FALSE,FALSE)); // true

eval(LESS(NUM(1),NUM(2))); // true

eval(LESS(PLUS(NUM(1),NUM(2)),MINUS(NUM(2),NUM(1)))); // false

## (2)
<TRUE>  
checkMetro(AREA("a", STATION "a"));  
checkMetro(AREA("a", AREA("a", STATION "a")));  
checkMetro(AREA("a", AREA("b", CONNECT(STATION "a", STATION "b"))));  
checkMetro(AREA("a", CONNECT(STATION "a", AREA("b", STATION "a"))));  

<FALSE>  
checkMetro(AREA("a", STATION "b"));  
checkMetro(AREA("a", AREA("a", STATION "b")));  
checkMetro(AREA("a", AREA("b", CONNECT(STATION "a", STATION "c"))));  
checkMetro(AREA("a", CONNECT(STATION "b", AREA("b", STATION "a"))));  
checkMetro(AREA("a", CONNECT(STATION "a", AREA("b", STATION "c"))));  

## (3)
val s = seq(1, 10); // val s = cons (1,fn) : int lazyList  

val i = infSeq(11); // val i = cons (11,fn) : int lazyList  

val f = filterMultiples(s, 2); // val f = cons (1,fn) : int lazyList  
val sFirst5 = firstN(s, 5); // val sFirst5 = [1,2,3,4,5] : int list  

val sFirst10 = firstN(s, 10); // val sFirst10 = [1,2,3,4,5,6,7,8,9,10] : int list  

val iFirst5 = firstN(i, 5); // val iFirst5 = [11,12,13,14,15] : int list  
val iNth10 = Nth(i, 10); // val iNth10 = SOME 20 : int option  

val fFirst5 = firstN(f, 5); // val fFirst5 = [1,3,5,7,9] : int list  

val sfm = filterMultiples(s,2); // val sfm = cons (1,fn) : int lazyList  
val x1 = firstN(sfm,20); // val x1 = [1,3,5,7,9] : int list  

val ifm = filterMultiples(i,3); // val ifm = cons (11,fn) : int lazyList  
val x2 = firstN(ifm,20); // val x2 = [11,13,14,16,17,19,20,22,23,25,26,28,...] : int list  

firstN(primes(),10); // val it = [2,3,5,7,11,13,17,19,23,29] : int list  

Nth(primes(),20); // val it = SOME 71 : int option  