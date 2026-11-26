# Lab 11: Mutation Testing with PIT

**Name:** ANAR BATBOLD  
**Student code:** B170910823

## Environment

`java -version`:

```text
openjdk version "17.0.21.0.2" 2026-10-22 LTS
OpenJDK Runtime Environment Microsoft-15779939 (build 17.0.21.0.2+1-LTS)
OpenJDK 64-Bit Server VM Microsoft-15779939 (build 17.0.21.0.2+1-LTS, mixed mode, sharing)
```

`mvn -version`:

```text
Apache Maven 3.9.16 (2bdd9fddda4b155ebf8000e807eb73fd829a51d5)
Maven home: C:\apache-maven-3.9.16
Java version: 17.0.21.0.2, vendor: Microsoft, runtime: C:\Program Files\Microsoft\jdk-17.0.21.21-hotspot
Default locale: en_US, platform encoding: Cp1252
OS name: "windows 11", version: "10.0", arch: "amd64", family: "Windows"
```

## Initial measurement

The starter had six passing tests. `results/jacoco-start.csv` reports 25/25 lines covered (100%) but only 38/41 branches covered. The first PIT run generated 63 mutations and killed 17 (27%), as recorded in `results/pit-start.txt`.

![JaCoCo report for the untouched starter: 25/25 lines and 38/41 branches](results/jacoco-start.png)

Line coverage says the lines ran; it does not say assertions would detect a changed return value or altered decision. The low mutation score exposes that gap: many changes to behavior passed despite every source line executing.

The full Maven and PIT console output and machine-readable JaCoCo CSV are saved as `results/mvn-verify-start.txt`, `results/pit-start.txt`, and `results/jacoco-start.csv`.

## A — Classification of the 46 surviving mutants

The initial PIT HTML report shows 46 survivors out of 63. I classify all as **test missing**, not equivalent: each mutation can alter an observable grade, GPA, exception, or scholarship result for an input in the documented specification. No initial survivor is being dismissed as equivalent.

| Code location | Surviving mutation(s) | Classification | Test action |
|---|---|---|---|
| `letterGrade` input validation | 2 changed conditional boundary | Test missing: accepting/rejecting exactly 0 or 100 changes valid-input behavior. | Assert boundary grades 0 and 100. |
| `letterGrade`, `score >= 90` | 1 replaced return value, 1 boundary, 1 comparison forced true, 1 forced false | Test missing: each can change which grade a score receives. | Assert exact grades and boundary-neighbor inputs. |
| `letterGrade`, `score >= 80` | 1 replaced return value, 1 boundary, 1 comparison forced true, 1 forced false | Test missing: the B cutoff and branch outcome are observable in the result. | Assert exact grades at 80 and 79.99. |
| `letterGrade`, `score >= 70` | 1 replaced return value, 1 boundary, 1 comparison forced true, 1 forced false | Test missing: the C cutoff and branch outcome can change a grade. | Assert exact grades at 70 and 69.99. |
| `letterGrade`, `score >= 60` | 1 replaced return value, 1 boundary, 1 comparison forced true, 1 comparison forced false | Test missing: the D/F cutoff and return value are observable. | Assert exact grades at 60 and 59.99. |
| `letterGrade` fallback | 1 replaced return value | Test missing: changing F to an empty string violates the grade mapping. | Assert exact F results. |
| `gpa` switch | 1 switch default moved to first case | Test missing: F can then receive A's grade points instead of zero. | Assert exact GPA for every letter-grade case, including F. |
| `gpa`, B and D cases | 2 double additions replaced with subtraction | Test missing: arithmetic changes the computed average. | Assert exact GPA values with B and D grades. |
| `gpa` final return | 1 double return replaced with `0.0` | Test missing: nonzero expected averages distinguish the mutated return. | Assert exact GPA values, including nonzero cases. |
| `scholarship` input validation | 2 changed conditional boundary, 1 comparison forced true | Test missing: boundary and valid input values determine whether the method throws. | Test GPA 0/4, negative GPA/credits, and credits 0. |
| `scholarship`, violation check | 2 conditional equality checks forced true/false | Test missing: changing the violation decision changes award eligibility. | Assert exact zero with a violation and normal awards without one. |
| `scholarship`, 3.8/15 rule | 1 return replaced with zero, 4 comparison changes, 2 boundary changes | Test missing: return and each GPA/credit threshold can alter the award tier. | Assert exact award at and around both cutoffs. |
| `scholarship`, 3.4/12 rule | 1 return replaced with zero, 4 comparison changes, 2 boundary changes | Test missing: return and each GPA/credit threshold can alter the award tier. | Assert exact award at and around both cutoffs. |
| `scholarship`, 3.0 rule | 1 return replaced with zero, 2 comparison changes, 1 boundary change | Test missing: the minimum eligibility cutoff and award value are observable. | Assert exact award at 3.0 and immediately below. |

PIT's HTML report was used to enumerate the survived mutation descriptions; the initial count agrees with the 46 survivors implied by `Generated 63 mutations Killed 17` in `results/pit-start.txt`.

## B — Strengthening the tests

### B1 — Exact-value assertions

I replaced the grade `assertNotNull` checks and the GPA/scholarship range assertions with exact expected values. This made errors in returned grades, averages, and award amounts visible without adding new inputs.

| Measurement | PIT result | Evidence |
|---|---:|---|
| Starter | 17/63 killed (27%) | `results/pit-start.txt` |
| B1 exact assertions | 45/63 killed (71%) | `results/pit-B1.txt` |

### B2 — Boundary and input-limit cases

I added exact checks at every letter-grade cutoff and its adjacent lower value, including 0 and 100. Scholarship tests check both 3.8/15 and 3.4/12 thresholds, the 3.0 minimum, GPA limits 0 and 4, credit limit 0, and invalid negative inputs; the exact GPA assertions already exercise A/B/C/D/F switch results.

| Measurement | PIT result | Evidence |
|---|---:|---|
| B2 boundary and limit tests | 63/63 killed (100%) | `results/pit-B2.txt` |

Final JaCoCo verification reports 25/25 lines and 41/41 branches in `results/jacoco-final.csv`. `results/mvn-verify-final.txt` records all 9 test methods passing.

![Final PIT report: 63/63 mutations killed](results/pit-final.png)

## C — Manual mutation without PIT

I manually changed `gpa >= 3.8` to `gpa > 3.8` and ran `mvn test`. The test `scholarship_returnsExactAwardsAtThresholds` failed with `expected: <100> but was: <70>`; this is preserved in `results/mvn-test-manual-mutant.txt`. I restored `src/main` afterward; it is unchanged from the `Starter` commit.

As an equivalent mutant example, changing `if (hasViolation)` to `if (hasViolation == true)` still passes all 9 test methods (`results/mvn-test-equivalent-mutant.txt`). The expressions have the same truth table and produce the same result for every input, so no test can distinguish them.

## Conclusion

Line and branch coverage measure execution, while mutation testing asks whether assertions detect changes in behavior. The starter executed every line but killed only 17 of 63 mutations, showing that execution alone did not establish test strength. Replacing range and non-null checks with exact expected values raised the score to 71%. Adding boundary tests raised it to 100%, including detection of threshold changes. PIT is useful for evaluating AI-generated tests because it checks what those tests can detect, not just which lines they execute. Surviving mutants then point to missing input cases or require a careful equivalence argument. Strong tests need both broad execution and assertions tied to the specification.

GitHub Copilot assisted with test improvements, mutation-report interpretation, and documentation; all Maven/PIT runs and measurements above were executed and checked in this workspace.
GitHub Copilot assisted with test improvements, mutation-report interpretation, and documentation; all Maven/PIT runs and measurements above were executed and checked in this workspace.
