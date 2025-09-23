# ECE230L-001---Lab04---Team12
Lab04 Files

# Lab 04 - SOP/POS and KMaps

In this lab, you’ve learned how to apply KMaps, Sum Of Products and Products of
sums to simplify digital logic equations. Then, you’ve proven out that they work
using an implemented design on your Basys3 boards.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Lab Summary

Summarize your learnings from the lab here.

## Lab Questions
### Why are the groups of 1’s (or 0’s) that we select in the KMap able to go across edges?
K-Maps can be seen as similar to a 3D object like a torus. The edges of the map can be folded across a 3D plane and touch the numbers across the map. We then will group the 1's and 0's into groups in multiples of two, making sure that each number is in a group and none is left out. 

### Why are the names Sum of Products and Products of Sums?
Sum of Products expressions are formed by OR-ing together the product terms, in which the Boolean function symbol would be a plus sign. The product terms derive from AND operations. Therefore, adding them together for a sum of product. 

Product of Sums expressions are formed by AND=ing the product terms together. That Boolean function symbol would be the multiplication sign. The product terms are derived from OR operations.


### Open the test.v file – how are we able to check that the signals match using XOR?
The XOR gate can help us check that the signals match by using its fundamental property: the output of an XOR gate is high ('1') if and only if its inputs are different and low ('0') if its inputs are the same. Therefore, if the inputs match the XOR will output 0 and if it doesn't match the gate will output a 1.

