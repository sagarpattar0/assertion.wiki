## Repitation Operators  
`property p;  
@(posedge clk) a \|-> ##1 b ##1 b ##1 b;  
endproperty   
a: assert property(p);`  

The above property checks that, if the signal “a” is high on given posedge of the clock, the signal “b” should be high for 3 consecutive clock cycles.

The Consecutive repetition operator is used to specify that a signal or a sequence will match continuously for the number of clocks specified.  

**Syntax**  
`signal [*n] or sequence [*n]
 
"n" is the number of repetitions.`  

with repetition operator above sequence can be re-written as,
