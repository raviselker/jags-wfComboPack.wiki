The JAGS wfComboPack module is an extension for JAGS that implements 7
deterministic functions representing different decision strategies:

  - [Take-the-best (TTB)](#take-the-best)
  - [TALLY](#tally)
  - [TALLYk](#tallyk)
  - [Weighted Additive (WADD)](#weighted-additive)
  - kReason
  - randomWalk
  - generalAccumulator

---

## Take-the-best

`TTB` returns a two-choice decision based on the Take-The-Best model

#### Usage
```R
choice <- TTB(stimA, stimB, s)
```

#### Arguments
|     |     |
| --- | --- |
| **stimA** | a vector that for a set of cues defines whether a cue is present for *stimulus A* yes (coded as **1**), or no (coded as **0**) |
| **stimB** | a vector that for a set of cues defines whether a cue is present for *stimulus B* yes (coded as **1**), or no (coded as **0**) |
| **s** | the order of the validities in ascending order (index highest validity first, index lowest validity last) |


##### Output
|     |     |
| --- | --- |
| **choice** | **1** if *stimulus A* is chosen, **0** if *stimulus B* is chosen, and **0.5** if neither is chosen |

---

## TALLY

`TALLY` returns a a two-choice decision and the rate of evidence based on the TALLY model

#### Usage
```R
output <- TALLY(stimA, stimB, s)
choice <- output[1]
ev <- output[2]
```

#### Arguments
|     |     |
| --- | --- |
| **stimA** | a vector that for a set of cues defines whether a cue is present for *stimulus A* yes (coded as **1**), or no (coded as **0**) |
| **stimB** | a vector that for a set of cues defines whether a cue is present for *stimulus B* yes (coded as **1**), or no (coded as **0**) |
| **s** | the order of the validities in ascending order (index highest validity first, index lowest validity last) |


##### Output
|     |     |
| --- | --- |
| **choice** | **1** if *stimulus A* is chosen, **0** if *stimulus B* is chosen, and **0.5** if neither is chosen |
| **ev** | rate of evidence, where a positive value represents evidence for *stimulus A*, a negative value evidence for *stimulus B*, and a zero value equal evidence for both |

---

## TALLYk

`TALLYk` returns a a two-choice decision and the rate of evidence based on the TALLYk model

#### Usage
```R
output <- TALLYk(stimA, stimB, s, k)
choice <- output[1]
ev <- output[2]
```

#### Arguments
|     |     |
| --- | --- |
| **stimA** | a vector that for a set of cues defines whether a cue is present for *stimulus A* yes (coded as **1**), or no (coded as **0**) |
| **stimB** | a vector that for a set of cues defines whether a cue is present for *stimulus B* yes (coded as **1**), or no (coded as **0**) |
| **s** | the order of the validities in ascending order (index highest validity first, index lowest validity last) |
| **k** | the number of cues to look at before a decision is made |


##### Output
|     |     |
| --- | --- |
| **choice** | **1** if *stimulus A* is chosen, **0** if *stimulus B* is chosen, and **0.5** if neither is chosen |
| **ev** | rate of evidence, where a positive value represents evidence for *stimulus A*, a negative value evidence for *stimulus B*, and a zero value equal evidence for both |

---

## Weighted Additive 

`WADD` returns a a two-choice decision and the rate of evidence based on the WADD model

#### Usage
```R
output <- WADD(stimA, stimB, v, s)
choice <- output[1]
ev <- output[2]
```

#### Arguments
|     |     |
| --- | --- |
| **stimA** | a vector that for a set of cues defines whether a cue is present for *stimulus A* yes (coded as **1**), or no (coded as **0**) |
| **stimB** | a vector that for a set of cues defines whether a cue is present for *stimulus B* yes (coded as **1**), or no (coded as **0**) |
| **v** | the validities of the cues |
| **s** | the order of the validities in ascending order (index highest validity first, index lowest validity last) |


##### Output
|     |     |
| --- | --- |
| **choice** | **1** if *stimulus A* is chosen, **0** if *stimulus B* is chosen, and **0.5** if neither is chosen |
| **ev** | rate of evidence, where a positive value represents evidence for *stimulus A*, a negative value evidence for *stimulus B*, and a zero value equal evidence for both |

---
