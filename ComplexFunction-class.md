This class represnet a ComplexFunctions such as: 

"plus(3x+3+x^2,x-2x)

plus(div(+1.0x +1.0,mul(mul(+1.0x +3.0,+1.0x -2.0),+1.0x -4.0)),2.0)

div(plus(-1.0x^4 +2.4x^2 +3.1,+0.1x^5 -1.2999999999999998x +5.0),-1.0x^4 +2.4x^2 +3.1)

The action you can imply on the complexfunction are: plus,divid,multiply,min,max,comp,none.

- plus-adding the two complex funtions.

- divid- dividing the two complex functions.

- multiply- multiply yhe two complex functions.

- min- returning the min function.

- max-retruning the max function.

- comp- making a complex function of the two functions, for example: f(g(x)).

- none- doesnt do any action on the functions.

In this class we created a number of functions such as: initFromstring,copy,equals,constructors,plus,mul,div,max,min,comp,none.

initFromString- getting a string and creating a new complexfunction from it.

equals- returns true or false if the the complexfunction is equals to this Object-the Object most likley will be a Monom,Polynom or ComplexFunction.

The equals function doesnt really tell if the two are equals 100%, becasuse it requires to compare the two functions in all the x-real number there is, so we tested the two functions in a range from -10 to 10, if the answer is true then we return true else false. 

copy - making a deep copy of the complexfunction.

