# MS Thesis

June 5
* tbd w/ HGate (look at diff function, DetGate); goal is to have gate with multiple outputs
* rewrite problem 1, problem 2

May 22
* Given an SLP with one gate, the determinant gate, going from $\mathbf{F}^{n^2} \rightarrow \mathbf{F}$, return the SLP computing the given SLP of the determinant and the Jacobian of the determinant with respect to the inputs. 

* Given an SLP of length $n$ for computing $f$, a polynomial map, from $\mathbf{F}^2 \rightarrow \mathbf{F}^3$ $\mathbf{F}$ field, how large is the SLP $G$ computing $f$ and the Jacobian of $f$? _give a bound, give a proof_ 

May 8
* look at M2 package `SLPexpressions`
  * write up/explain data types present, eg everything derived from type `Gate`
  * in particular, look into gate called `DeterminantGate` (or maybe `DetGate`?)
* technical terms to look up, and concisely define in overleaf:
  * straight line program 
  * auto differentiation
  * arithmetic circuits 