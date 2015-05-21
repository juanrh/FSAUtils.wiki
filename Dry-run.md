# Dry run
```scala
import de.dominicscheurer.fsautils._
import de.dominicscheurer.fsautils.RegularExpressions._
import de.dominicscheurer.fsautils.Conversions._
val r = (('a*) + ('b & ('b*) & 'a))* : RE
```
then
```scala
scala> r match {case Star(x) => x}
<console>:18: warning: match may not be exhaustive.
It would fail on the following inputs: Concat(_, _), Empty(), L(_), Or(_, _)
              r match {case Star(x) => x}
              ^
res3: de.dominicscheurer.fsautils.RegularExpressions.RE = (('a)* + (('b & ('b)*) & 'a))

scala> r match {case Star(Or(x, _ )) => x}
<console>:18: warning: match may not be exhaustive.
It would fail on the following input: Star(Concat(_, _))
              r match {case Star(Or(x, _ )) => x}
              ^
res5: de.dominicscheurer.fsautils.RegularExpressions.RE = ('a)*
```

# Tests
With Scala 2.10.4 tests are passing
```
[info] Test:
[info] A DFA
[info] - should equal its expected minimization
[info] - should equal the equivalent NFA
[info] - should not be changed by and/or operations with itself
[info] - should be stable under double negation
[info] - should be stable under serialization
[info] - should be stable under Regular Expression building
[info] The result of a DFA minus itself
[info] - should be empty
[info] The cut of a DFA with its star
[info] - should be the DFA again
[info] An NFA
[info] - should equal the equivalent DFA
[info] - should not be changed by and/or operations with itself
[info] - should be stable under double negation
[info] - should be stable under serialization
[info] - should be stable under Regular Expression building
[info] The result of an NFA minus itself
[info] - should be empty
[info] The cut of an NFA with its star
[info] - should be the NFA again
[info] RegExp operations
[info] - should behave according to the corresponding automaton operations
[info] ScalaTest
[info] Run completed in 18 seconds, 868 milliseconds.
[info] Total number of tests run: 16
[info] Suites: completed 1, aborted 0
[info] Tests: succeeded 16, failed 0, canceled 0, ignored 0, pending 0
[info] All tests passed.
[info] Passed: Total 16, Failed 0, Errors 0, Passed 16
[success] Total time: 33 s, completed may 21, 2015 5:06:42 p.m.
```