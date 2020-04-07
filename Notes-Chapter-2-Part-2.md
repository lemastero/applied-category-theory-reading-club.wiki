A **poset** is a preorder that obeys:
* if x ≤ y and y ≤ x then x = y (**antisymmetry** condition) 

Fact:
Every preorder is equivalent to a poset.

If we have preorder that is not a poset so exists A -> B and B -> A then, it is equivalent to poset where A and B are "collapsed" into a single object.


A **monoidal preorder** (P, ≤, e, ⊗) where:
* (P, ≤) is preorder
* ⊗ is a function ⊗ : PxP -> P
such that
* ⊗ is associative: a ⊗ (b ⊗ c) = (a ⊗ b) ⊗ c
* ⊗ is unital: a ⊗ e = a = e ⊗ a
* monotonicity condition holds: if a ≤ b and b ≤ c then a ⊗ b ≤ c ⊗ d

Examples of monoidal preorders:
* Bool = ({true, false}, =>, T, and)
* Cost = ([0, ∞], >=, 0, +)
* Power set of X = (P(X), ⊆, X, ∩)

Wiring diagrams for monoidal preorder (P, ≤, e, ⊗)
* element of P is represented as a label
* ≤ is represented as a box
* e (TODO we can omit?)
* p ⊗ q are parallel lines from/to box 

Monoidal preorder (P, ≤, e, ⊗) is **symmetric** when:
* a ⊗ b ≤ b ⊗ a (**symmetry condition**).