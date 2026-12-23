# pmd-rulesets

Eurotech's PMD rulesets for Kura projects: the Eurotech Java Coding Standard (EJCS), and the traceability annotations of
the tests.

## Rulesets

| File | Scope |
| --- | --- |
| [`eurotech-java-ruleset-BI.xml`](src/main/resources/eurotech-java-ruleset-BI.xml) | Basic Integrity: every rule except clause 5.11 |
| [`eurotech-java-ruleset-SIL2.xml`](src/main/resources/eurotech-java-ruleset-SIL2.xml) | SIL 2: every rule, including clause 5.11 |
| [`kura-test-annotations-ruleset.xml`](src/main/resources/kura-test-annotations-ruleset.xml) | Tests only: the [test annotations](#test-annotations) |

Each ruleset is a single, self-contained file. The SIL 2 ruleset is the Basic Integrity ruleset plus the clause 5.11
rules `EJCS-X10-UncheckedIntegerArithmetic`, `EJCS-X13-UnvalidatedBoundaryParameter` and
`EJCS-X14-AssertForValidation`; every other rule is defined identically in both files (this is enforced by the tests).

The rulesets target PMD 7.27.0.

Every EJCS rule is named after the rule of the standard it enforces: a custom check is `EJCS-Xnn-<Name>`, and a built-in PMD rule is
referenced as `EJCS-<nnn>-<PmdRuleName>` (for example `EJCS-001-LabeledStatement`), following the coverage map of the
standard. Reports, suppressions (`@SuppressWarnings("PMD.EJCS-001-LabeledStatement")`), baseline files and imported
SonarQube issues (`external_pmd:EJCS-...`) therefore carry the EJCS reference and can be filtered by it.

## Usage

Reference a ruleset from `maven-pmd-plugin` by its raw URL, pinned to a tag or commit:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-pmd-plugin</artifactId>
    <version>3.28.0</version>
    <configuration>
        <rulesets>
            <ruleset>https://raw.githubusercontent.com/eclipse-kura/pmd-rulesets/<tag-or-commit>/src/main/resources/eurotech-java-ruleset-SIL2.xml</ruleset>
        </rulesets>
    </configuration>
    <dependencies>
        <dependency>
            <groupId>net.sourceforge.pmd</groupId>
            <artifactId>pmd-java</artifactId>
            <version>7.27.0</version>
        </dependency>
    </dependencies>
</plugin>
```

The boundary rules `EJCS-X13` and `EJCS-X14` take a `scope` property, a regex of the packages they apply to (`.*`
by default).

## Test annotations

`kura-test-annotations-ruleset.xml` checks that the tests carry the annotations of
[kura-test-annotations](https://github.com/eclipse-kura/kura-test-annotations). These rules are not part of the EJCS, so
they have their own prefix, `TST-nn`. They look only at test methods: `@Test` of JUnit 4 and JUnit 5, and
`@ParameterizedTest`, `@RepeatedTest`, `@TestFactory` and `@TestTemplate` of JUnit 5.

| Rule | Reports |
| --- | --- |
| `TST-01-UnannotatedTest` | a test with none of the annotations; the rules up to `TST-07` skip it, so it gives one issue |
| `TST-02-MissingTestIssue` | neither `@TestIssue` nor `@TestRequirement` |
| `TST-03-MissingTestLevel` | no `@TestLevel` |
| `TST-04-MissingTestTechnique` | no `@TestTechnique` |
| `TST-05-MissingTestDescription` | no `@TestDescription` |
| `TST-06-MissingTestData` | no `@TestData`, and no `TestSpecification.data` call in the test body |
| `TST-07-MissingTestExpectedResults` | no `@TestExpectedResults`, and no `TestSpecification.expectedResults` call in the test body |
| `TST-08-InvalidTestIssue` | a `@TestIssue` value that is not a Jira issue key |
| `TST-09-BlankText` | a blank text in an annotation or in a `TestSpecification` call |

- An empty list, as in `@TestTechnique({})`, counts as missing.
- `@TestId` is ignored: it does not replace `@TestDescription`, and a test with only `@TestId` counts as unannotated.
- `TST-08` takes an `issuePattern` property, the regex of the accepted issue keys.
- `TST-08` and `TST-09` check string literals only, not constants.
- The annotations are matched by simple name, so PMD does not need them on its class path.

Run it on the test sources, in its own `maven-pmd-plugin` execution with `includeTests` set to `true`, so that the EJCS
rules do not apply to the tests.

## Layout

```
src/main/resources/                         the rulesets
src/test/java/org/eclipse/kura/pmd/
    TestedRules.java                        rules covered by test files, per ruleset
    Sil2RulesetTest.java                    runs the test files against the SIL 2 ruleset
    BasicIntegrityRulesetTest.java          runs the same test files against the Basic Integrity ruleset
    TestAnnotationsRulesetTest.java         runs the TST test files against the test annotations ruleset
    RulesetIntegrityTest.java               rulesets load cleanly, shared rules are identical, every rule is tested
src/test/resources/org/eclipse/kura/pmd/xml/
    <RuleName>.xml                          test cases of one rule
```

Tests use PMD's [rule testing framework](https://docs.pmd-code.org/latest/pmd_userdocs_extending_testing.html): each
`<RuleName>.xml` holds code snippets with the expected number of violations and their lines. Every custom rule has a
test file, and so does every built-in rule whose properties the rulesets override.

## Building

Requires JDK 17 or later (the test framework uses JUnit 6).

```sh
mvn verify
```

## Adding or changing a rule

1. Edit the rule in `eurotech-java-ruleset-SIL2.xml` and, unless it belongs to clause 5.11 only, make the same change
   in `eurotech-java-ruleset-BI.xml`. A `TST` rule is only in `kura-test-annotations-ruleset.xml`.
2. Add or update `src/test/resources/org/eclipse/kura/pmd/xml/<RuleName>.xml` with cases that violate the rule and
   cases that comply with it.
3. List a new rule in `TestedRules.java`.
4. Run `mvn verify`.

Rule messages are formatted with `java.text.MessageFormat`: a single quote is an escape character and is dropped from
the output, so write `''` for an apostrophe, or rephrase.
