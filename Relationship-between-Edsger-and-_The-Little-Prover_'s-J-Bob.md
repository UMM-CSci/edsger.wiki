[The book _The Little Prover_](https://mitpress.mit.edu/books/little-prover) presents a simple theorem prover called J-Bob that is is some ways similar to what our goals are with Edsger, while different in others. Both are proof checkers that, for example, can be used by people new-ish to these ideas (e.g., college students) to confirm the correctness of their proofs. The base logics, however, are somewhat different and the way that proofs are written and what needs to be checked are quite different.

In one important sense J-Bob's "job" is "easier" than Edsger's, as proposed proofs in J-Bob require precise specifications of which sub-expressions (called "focuses" in _The Little Prover_) will be rewritten. I'd like Edsger to not require that level of specification – I don't think it's necessary and adds quite a lot to the "clutter" of proofs. That said, there is probably an argument for requiring a high level of precision in introductory proofs, but since we'll have a decent GUI I think we can use selection and highlighting to provide that kind of specification without cluttering up the proofs.

Both checkers are essentially rewrite systems that prove statements by rewriting expressions using axioms and theorems. Where Edsger proofs will frequently take the form of rewriting an expression `P` to some other expression `Q`, J-Bob is limited to proving that an expression equivalent to `true`. This obviously isn't a major issue since any proof that rewrites `P` to `Q` can be easily converted to a proof that `P ≣ Q`.

As an example, consider this simple Edsger-style proof that `A ⟹ (B ⟸ C) ≣ A ∧ C ⟹ B`:

```
  A ⟹ (B ⟸ C)
≣    < (3.58) Axiom, Consequence >
  A ⟹ (C ⟹ B)
≣    < (3.65) Shunting >
  A ∧ B ⟹ C 
```

In this there is no explicit specification of where the substitutions occur. The first step, for example, rewrites the inner expression `(B ⟸ C)` to `(C ⟹ B)`; since this isn't explicitly specified Edsger will need to search for the correct sub-expression matches in the statements both before and after the substitution.

This proof in a more J-Bob style (making a bunch of assumptions, inventing a bunch of names, and generally being pretty liberal with things) might look something like:

```clojure
(J-Bob-step (gries-and-schnieider)
   `(equal (⟹ a (⟸ b c))
           (⟹ (∧ a b) c))
   `(((1) (axiom-3.58-consequence b c))
     (()  (thm-3.65-shunting a c b))))
```

Here we have to specify exactly which sub-expression we're substituting. In the first step the `(1)` indicates that we're rewriting the first argument of the expression (i.e., `(⟸ b c)`). In the second step the `()` indicates that we're rewriting the entire expression. In the J-Bob proof we also explicitly provide the substitution by passing in expressions as arguments. In the second step, for example, passing in `a c b` is essentially equivalent to performing the substitution:

```
(p ∧ q ⟹ r ≣ p ⟹ (q ⟹ r))[p, q, r := a, c, b]
```

That, combined with the explicit specification of which (sub)expression needs to be replaced essentially eliminates any need for search in J-Bob. In Edsger if we don't specify the (sub)expressions and substitutions then we will need to perform search to work these things out. Unification should essentially sort out the substitutions; finding the sub-expressions will be a search problem, but not a hard one given the reasonably small scale of the search spaces involved. Since Edsger provides all the intermediate expressions in the proof, there are probably not more than a few to a half-dozen possible sub-expression matches with either the expressions before or after the substitution, so there will be less than a 100 cases to check which is easy on modern hardware.