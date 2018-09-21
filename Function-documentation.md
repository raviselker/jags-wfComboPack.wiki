The JAGS wfComboPack module is an extension for JAGS that implements 7
deterministic functions representing different decision strategies:

  - [Take-the-best](#take-the-best)
  - [TALLY](#tally)
  - [TALLYk](#tallyk)
  - [Weighted Additive](#weighted-additive)
  - [k-Reason](#k-reason)
  - [Random Walk](#random-walk)
  - [General Accumulator](#general-accumulator)

---

## Take-the-best

`TTB` returns a two-choice decision based on the Take-the-best model

#### Usage
```R
choice <- TTB(stimA, stimB, s)
```

#### Arguments (3)
|     |     |
| --- | --- |
| **stimA** | a vector that for a set of cues defines whether a cue is present for *stimulus A* yes (coded as **1**), or no (coded as **0**) |
| **stimB** | a vector that for a set of cues defines whether a cue is present for *stimulus B* yes (coded as **1**), or no (coded as **0**) |
| **s** | a vector defining the order of the validities in ascending order (index highest validity first, index lowest validity last) |


##### Output (1)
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

#### Arguments (3)
|     |     |
| --- | --- |
| **stimA** | a vector that for a set of cues defines whether a cue is present for *stimulus A* yes (coded as **1**), or no (coded as **0**) |
| **stimB** | a vector that for a set of cues defines whether a cue is present for *stimulus B* yes (coded as **1**), or no (coded as **0**) |
| **s** | a vector defining the order of the validities in ascending order (index highest validity first, index lowest validity last) |


##### Output (2)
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

#### Arguments (4)
|     |     |
| --- | --- |
| **stimA** | a vector that for a set of cues defines whether a cue is present for *stimulus A* yes (coded as **1**), or no (coded as **0**) |
| **stimB** | a vector that for a set of cues defines whether a cue is present for *stimulus B* yes (coded as **1**), or no (coded as **0**) |
| **s** | a vector defining the order of the validities in ascending order (index highest validity first, index lowest validity last) |
| **k** | a scalar defining the maximum number of cues to look at before a decision is made |


##### Output (2)
|     |     |
| --- | --- |
| **choice** | **1** if *stimulus A* is chosen, **0** if *stimulus B* is chosen, and **0.5** if neither is chosen |
| **ev** | rate of evidence, where a positive value represents evidence for *stimulus A*, a negative value evidence for *stimulus B*, and a zero value equal evidence for both |

---

## Weighted Additive 

`WADD` returns a a two-choice decision and the rate of evidence based on the Weighted Additive model

#### Usage
```R
output <- WADD(stimA, stimB, v, s)
choice <- output[1]
ev <- output[2]
```

#### Arguments (4)
|     |     |
| --- | --- |
| **stimA** | a vector that for a set of cues defines whether a cue is present for *stimulus A* yes (coded as **1**), or no (coded as **0**) |
| **stimB** | a vector that for a set of cues defines whether a cue is present for *stimulus B* yes (coded as **1**), or no (coded as **0**) |
| **v** | a vector defining the validities of the cues |
| **s** | a vector defining the order of the validities in ascending order (index highest validity first, index lowest validity last) |


##### Output (2)
|     |     |
| --- | --- |
| **choice** | **1** if *stimulus A* is chosen, **0** if *stimulus B* is chosen, and **0.5** if neither is chosen |
| **ev** | rate of evidence, where a positive value represents evidence for *stimulus A*, a negative value evidence for *stimulus B*, and a zero value equal evidence for both |

---

## k-Reason

`kReason` returns a a two-choice decision, the number of cues needed to be checked to get to this decision, and the rate of evidence for stimulus A and B based on the k-Reason model

#### Usage
```R
output <- kReason(stimA, stimB, s, bound)
choice <- output[1]
nCues <- output[2]
evA <- output[3]
evB <- output[4]
```

#### Arguments (4)
|     |     |
| --- | --- |
| **stimA** | a vector that for a set of cues defines whether a cue is present for *stimulus A* yes (coded as **1**), or no (coded as **0**) |
| **stimB** | a vector that for a set of cues defines whether a cue is present for *stimulus B* yes (coded as **1**), or no (coded as **0**) |
| **s** | a vector defining the order of the validities in ascending order (index highest validity first, index lowest validity last) |
| **bound** | a scalar defining the decision bound |



##### Output (4)
|     |     |
| --- | --- |
| **choice** | **1** if *stimulus A* is chosen, **0** if *stimulus B* is chosen, and **0.5** if neither is chosen or both are chosen at the same time |
| **nCues** | number of cues looked at before making the decision |
| **evA** | rate of evidence for *stimulus A* |
| **evB** | rate of evidence for *stimulus B* |

---

## Random Walk

`randomWalk` returns a a two-choice decision, the number of cues needed to be checked to get to this decision, and the rate of evidence based on the Random Walk model

#### Usage
```R
output <- randomWalk(stimA, stimB, v, s, k, bias, bound)
choice <- output[1]
nCues <- output[2]
ev <- output[3]
```

#### Arguments (7)
|     |     |
| --- | --- |
| **stimA** | a vector that for a set of cues defines whether a cue is present for *stimulus A* yes (coded as **1**), or no (coded as **0**) |
| **stimB** | a vector that for a set of cues defines whether a cue is present for *stimulus B* yes (coded as **1**), or no (coded as **0**) |
| **v** | a vector defining the validities of the cues |
| **s** | a vector defining the order of the validities in ascending order (index highest validity first, index lowest validity last) |
| **k** | a scalar defining the maximum number of cues to look at before a decision is made |
| **bias** | a scalar defining the bias towards either decision A or B |
| **bound** | a scalar defining the decision bound |

##### Output (3)
|     |     |
| --- | --- |
| **choice** | **1** if *stimulus A* is chosen, **0** if *stimulus B* is chosen, and **0.5** if neither is chosen or both are chosen at the same time |
| **nCues** | number of cues looked at before making the decision |
| **ev** | rate of evidence, where a positive value represents evidence for *stimulus A*, a negative value evidence for *stimulus B*, and a zero value equal evidence for both |

---

## General Accumulator

`generalAccumulator` returns a a two-choice decision, the number of cues needed to be checked to get to this decision, and the rate of evidence for stimulus A and B based on the General Accumulator model

#### Usage
```R
output <- generalAccumulator(stimA, stimB, v, s, k, bias, lower, upper)
choice <- output[1]
nCues <- output[2]
evA <- output[3]
evB <- output[4]
```

#### Arguments (8)
|     |     |
| --- | --- |
| **stimA** | a vector that for a set of cues defines whether a cue is present for *stimulus A* yes (coded as **1**), or no (coded as **0**) |
| **stimB** | a vector that for a set of cues defines whether a cue is present for *stimulus B* yes (coded as **1**), or no (coded as **0**) |
| **v** | a vector defining the validities of the cues |
| **s** | a vector defining the order of the validities in ascending order (index highest validity first, index lowest validity last) |
| **k** | a scalar defining the maximum number of cues to look at before a decision is made |
| **bias** | a scalar defining the bias towards either decision A or B |
| **lower** | a scalar defining the lower decision bound for *stimulus B* |
| **upper** | a scalar defining the upper decision bound for *stimulus A* |


##### Output (4)
|     |     |
| --- | --- |
| **choice** | **1** if *stimulus A* is chosen, **0** if *stimulus B* is chosen, and **0.5** if neither is chosen or both are chosen at the same time |
| **nCues** | number of cues looked at before making the decision |
| **evA** | rate of evidence for *stimulus A* |
| **evB** | rate of evidence for *stimulus B* |

---