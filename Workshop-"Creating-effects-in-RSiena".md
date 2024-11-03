### Workshop "Constructing effects in RSiena"
  
Teacher: Tom A.B. Snijders    
(University of Groningen / University of Oxford)
  
_The workshop will be online_  
  
This is a workshop for RSiena users. There are no financial costs.  
The aim is that workshop participants will be able to create their own effects.  
A prerequisite for the workshop is a basic knowledge of C++ programming; and experience with `RSiena`, of course.   
Registration is closed.    

***

#### _Preparations to do before the course_

* Make sure that you know about the concept of `inheritance` in C++.
* Find out (if it is new to you) how to install the `RSiena` package from source.   

These two things are treated in https://www.stats.ox.ac.uk/~snijders/siena/Workshop_Effects.htm.    

* To get a sense of some straightforward C++ classes that are used for creating effects,
look at the following examples of C++ classes in `RSiena`:    
1. The function which is used for the behavior effect `avXAlt`:    
[AverageReciprocatedAlterEffect.h](https://github.com/stocnet/rsiena/blob/main/src/model/effects/AverageReciprocatedAlterEffect.h)    
and the corresponding .cpp file        
[AverageReciprocatedAlterEffect.cpp](https://github.com/stocnet/rsiena/blob/main/src/model/effects/AverageReciprocatedAlterEffect.cpp)       
2. The function which is used for the network effect effects `inPop`, `inPopSqrt`, and `inPop.c`:       
[IndegreePopularityEffect.h](https://github.com/stocnet/rsiena/blob/main/src/model/effects/IndegreePopularityEffect.h)     
and the corresponding .cpp file   
[IndegreePopularityEffect.cpp](https://github.com/stocnet/rsiena/blob/main/src/model/effects/IndegreePopularityEffect.cpp)       
 Also look at their definitions in the manual; calculating the effect statistics in these classes is done by the use of, respectively, `egoStatistic` and `tieStatistic`.     
You are just requested to take a look and try to make sense of what is going on there.
   
***

#### _Programme_

#### _Tuesday November 5, 2024; 10.00-12.00 (time zone Amsterdam NL)_      
_Rhythm:_     
we will be online     
10.00-10.15, short break, 10.20-10.35, short break, 10.40-10.50;    
break;        
11.05-11.20, short break, 11.25-11.40, short break, 11.45-12.00.     
(This is to avoid 'online fatigue'; let us see if it works.) 

I will treat the following slide presentations :

*   _Effects in RSiena: The R side_    :  
[Effects_basis_s.pdf](https://github.com/user-attachments/files/17611246/Effects_basis_s.pdf)
    
*   _Effects in RSiena on the C++ side_    :  
[Effects_C_s.pdf](https://github.com/user-attachments/files/17611243/Effects_C_s.pdf)


We shall see how far I get.  
In any case, we should come far enough so that you can make the assignment.   

*  _Assignment_    :    
[Effects_assignment_s.pdf](https://github.com/user-attachments/files/17529923/Effects_assignment_s.pdf)

***

#### _Monday November 11, 2024; 14.00-16.00 (time zone Amsterdam NL)_   

_Provisional programme_    
* Treat the assigment
* Question time 
* Whatever is left
* Question time again.

*** 