Topos Institute - Applied Category Theory MIT Course 18.S097
* [video playlist](https://www.youtube.com/watch?v=UusLtx9fIjs&list=PLhgq-BqyZ7i5lOqOqqRiS0U5SwTmPpHQ5)
* [7Sketches (book)](http://math.mit.edu/~dspivak/teaching/sp18/7Sketches.pdf)
* [John Baez lectures - chapters: 1 - 4](https://www.azimuthproject.org/azimuth/show/Applied+Category+Theory+Course)
* [courese website - exercises](http://brendanfong.com/7sketches.html)

# Others Category Theory meetups

* Applied Category Theory Munich [www](https://www.meetup.com/Applied-Category-Theory-Munich/), [wiki](https://github.com/drever/act-munich) (in German)
* Maryland Applied Category Theory Group [www](https://mdcats.github.io/), [video](https://mdcats.github.io/pages/Videos.html)

# Schedule

## 2020-01-28
[Chapter 1, video 1](https://www.youtube.com/watch?v=UusLtx9fIjs)

## 2020-02-11
[Chapter 1, video 2](https://www.youtube.com/watch?v=2BYl7NgHjvc&list=PLhgq-BqyZ7i5lOqOqqRiS0U5SwTmPpHQ5&index=2)

## 2020-02-25
[Chapter 1](http://math.mit.edu/~dspivak/teaching/sp18/7Sketches.pdf#page=13) of Seven Sketches in Compositionality

Examples of [semilattice](https://ncatlab.org/nlab/show/semilattice):
* [CRDTs](https://en.wikipedia.org/wiki/Conflict-free_replicated_data_type#State-based_CRDTs)
* [Scala type hierarchy](https://stackoverflow.com/questions/27427172/whys-type-lattice-in-scala)
* Propagators ([George Wilson - An Intuition for Propagators](https://www.youtube.com/watch?v=nY1BCv3xn24))

[Ivano's Notes](chapter1-notes-ivano)

## 2020-03-24
[Chapter 2, video 1](https://www.youtube.com/watch?v=Cf3tsAeGhBg&list=PLhgq-BqyZ7i5lOqOqqRiS0U5SwTmPpHQ5&index=3)  
* [Piter's notes](Notes-Chapter-2-Part-1)

## 2020-03-31
[Chapter 1](http://math.mit.edu/~dspivak/teaching/sp18/7Sketches.pdf) (catch-up session)

## 2020-04-07
[Chapter 2, video 2](https://www.youtube.com/watch?v=DvI3jzFNbEU&list=PLhgq-BqyZ7i5lOqOqqRiS0U5SwTmPpHQ5&index=4)
* [Piter's notes - (symmetric) monoidal preorders, enriched categories, metric spaces](Notes-Chapter-2-Part-2)
* [Piter's notes from TheCatsters: Metric Spaces Enriched Categories](TheCatsters-Metric-Spaces-Enriched-Categories)
* enriched categories are used in [Profunctor optics, a categorical update](https://arxiv.org/abs/2001.07488) by 
Bryce Clarke, Derek Elkins, Jeremy Gibbons, Fosco Loregian, Bartosz Milewski, Emily Pillmore, Mario Román
* [calendar with online events around CT](https://teamup.com/ksfss6k4j1bxc8vztb) thanks to [Ivano](https://github.com/ivanopagano)

## 2020-04-21
[7Sketches (book) chapter 2](http://math.mit.edu/~dspivak/teaching/sp18/7Sketches.pdf)
* [Partial encoding of chapter 1 & 2 in Scala](https://github.com/lemastero/svarog/pull/2/commits/404436d9cf164bf605e8c456487bae41bd6fb948) (commit with [refactor of laws - introduce helper method to V-Category](https://github.com/lemastero/svarog/commit/36c439a19f2e89ec1a5a9c3d87e069921517c2d7))
* matrix n-exponent in quantales is like finding page rank - graph theory
* Markov process & probability as enrichement

## 2020-04-28
Chapter 3: [video 1](https://www.youtube.com/watch?v=T2vge38STok&list=PLhgq-BqyZ7i5lOqOqqRiS0U5SwTmPpHQ5&index=5) + [video 2](https://www.youtube.com/watch?v=uqxy5MZrQtI&list=PLhgq-BqyZ7i5lOqOqqRiS0U5SwTmPpHQ5&index=6)

## 2020-05-19
Chapter 4: [video 1](https://www.youtube.com/watch?v=4Uqgsy3zrjs&list=PLhgq-BqyZ7i5lOqOqqRiS0U5SwTmPpHQ5&index=7)
* Topics: `V-profunctor`, `feasibility relations`, `composition of V-profunctors`, `identity V-profunctor`
* composition is like `def phipsi(p, r) = Q.exists(q => phi(p, q) && psi(q, r))` but exists is more like forall and somehow integrated :)
* Andrea Censi https://censi.science/ other publications at arxiv [1512.08055](https://arxiv.org/abs/1512.08055), [1609.03103](https://arxiv.org/abs/1609.03103), [2005.04715](https://arxiv.org/abs/2005.04715)
* companion and cojoin looks like  
```scala
cokleisli: F[A] => B  
kleisli: A => F[B]  
```

```Haskell
class Profunctor p where
  dimap :: (aa -> a) -> (b -> bb) -> p a b -> p aa bb

-- companion
newtype Cokleisli p a b = Cokleisli { runCokleisli :: p a -> b }

instance Functor p => Profunctor (Cokleisli p) where
  dimap f g  (Cokleisli p) = Cokleisli (g . p . fmap f)

-- cojoin
newtype Kleisli p a b = Kleisli { runKleisli :: a -> p b }

instance Functor p => Profunctor (Kleisli p) where
  dimap f g (Kleisli p) = Kleisli (fmap g . p . f)
```

## 2020-06-02
Profunctor optics - use in FP [PDF](https://www.cs.ox.ac.uk/people/jeremy.gibbons/publications/poptics.pdf), [video](https://www.youtube.com/watch?v=sfWzUMViP0M)

## 2020-06-16
Instead event [Basic optics: lenses, prisms, and traversals](https://www.47deg.com/academy/2020-06-16-Basic-optics-lenses-prisms-and-traversals-talk/), [(video)](https://www.youtube.com/watch?v=geV8F59q48E)

## 2020-06-02
Profunctor optics - use in FP [PDF](https://www.cs.ox.ac.uk/people/jeremy.gibbons/publications/poptics.pdf), [video](https://www.youtube.com/watch?v=sfWzUMViP0M)

* [non-regular data types](https://twanvl.nl/blog/haskell/non-regular1)

## 2020-07-14
Profunctor optics - use in FP [PDF](https://www.cs.ox.ac.uk/people/jeremy.gibbons/publications/poptics.pdf), [video](https://www.youtube.com/watch?v=sfWzUMViP0M)
* [nLab - strong monads](https://ncatlab.org/nlab/show/strong+monad)

## 2020-07-23
Profunctor optics - use in FP [PDF](https://www.cs.ox.ac.uk/people/jeremy.gibbons/publications/poptics.pdf), [video](https://www.youtube.com/watch?v=sfWzUMViP0M) Chapter 4.1-4.2
* [WIP impl in Scala by lemastero](https://github.com/lemastero/scala_typeclassopedia/pull/232/files)
* more on existential types: [Ghosts of Departed Proofs](https://kataskeue.com/gdp.pdf)

## 2020-09-01
Zuzia: Profunctor optics - use in FP [PDF](https://www.cs.ox.ac.uk/people/jeremy.gibbons/publications/poptics.pdf), [video](https://www.youtube.com/watch?v=sfWzUMViP0M) Chapter 5
* data lens has profunctor optics: https://github.com/ekmett/lens/pull/923 
* Chris Penner implemented profunctor optics live on YouTube: https://www.youtube.com/watch?v=i0yMe7UQ9a0
* Program imperatively using Haskell lenses http://www.haskellforall.com/2013/05/program-imperatively-using-haskell.html
* Intro To Kaleidoscopes: Optics For Aggregating Data Through Applicatives https://chrispenner.ca/posts/kaleidoscopes
* [zio-prelude](https://github.com/zio/zio-prelude) talk: https://www.youtube.com/watch?v=OwmHgL9F_9Q

## 2020-09-16, 2020-09-01
Tomasz: Relational Algebra by Way of Adjunctions, [paper](https://www.cs.ox.ac.uk/jeremy.gibbons/publications/reladj.pdf), [video](https://www.youtube.com/watch?v=4g86dRKiVyU)

## 2020-10-27
[RAbWoA](https://www.cs.ox.ac.uk/jeremy.gibbons/publications/reladj.pdf) Section 1, fragments from Section 2.4 (adjunctions)   
[Piter PR with notes](https://github.com/lemastero/applied-category-theory-reading-club/pull/1)  

## 2020-11-17
[RAbWoA](https://www.cs.ox.ac.uk/jeremy.gibbons/publications/reladj.pdf) Sections 2.1 category, 2.2 functor 2.3 natural transformations up to horizontal composition

* initial object - makes sense as you need dual concept to final (terminal) object

* functor is two different mappings:
```scala
F_Obj(id(A)) = id(F_Obj(A))
F_Fun(f compose g) = F_Fun(f) compose F_Fun(g)
```

* functor composition is nesting
`F[G[A]]`

* natural transformation

 Scala example: headOption
```scala
 List(1,2,3) headOption == Option(1)
 List() headOption == None
```

 Haskell example:
```Haskell
safeHead: [] => Maybe
```

 * naturality square
```scala 
               headOption
 List(1,2,3) -------------> Option(1)
   |                           | 
   | map(_ * 2)                | map(_ * 2)
   |                           |
   \/                          \/
 List(2,6,8) ----------->   Option(2)
              headOption
```

* mapping from Bag->Set is like distinct (in Scala/SQL) turns collection into collection without duplicates

* horizontal composition of natural transformations

```scala
List[*] ~> Option[*] ~> Either[Throwable, *]
```

* TODO vertical composition of natural transformations

Some Scala encoding of: https://github.com/unktomi/stuff/blob/master/containers/AbstractNonsense.scala#L85-L125

* explanations of Adjuctions  
  - (Runar talk) https://www.youtube.com/watch?v=TNtntlVo4LY  
  - (TheCatsters): https://www.youtube.com/watch?v=loOJxIOmShE&list=PL54B49729E5102248     

* just in case we want to watch sth - I tested https://sync-tube.de/ looks good

## 2020-12-01
[RAbWoA](https://www.cs.ox.ac.uk/jeremy.gibbons/publications/reladj.pdf) from horizontal composition at Sections 2.3