<p align="center"><img src="docs/assets/var-good-bad-ugly-banner.svg" width="100%" alt="var-good-bad-ugly: open scissors in the shape of the letter V. It cuts both ways."></p>

# `var`: The Good, the Bad and the Ugly

[![CI](https://github.com/topchiyski/var-good-bad-ugly/actions/workflows/ci.yml/badge.svg)](https://github.com/topchiyski/var-good-bad-ugly/actions/workflows/ci.yml)

**Where Java `var` helps, hurts and infers surprising types.**

This is the code behind my LinkedIn article [Why Your Java `var` Code Fails Code Review](https://www.linkedin.com/pulse/why-your-java-var-code-fails-review-stoyan-topchiyski-xwome).

The repository contains runnable Java 25 examples of where `var` helps, where it hurts, and where it infers a surprising type.

Tag [`v1.0.0`](https://github.com/topchiyski/var-good-bad-ugly/tree/v1.0.0) is the version that was current when the article was published. The article was updated since; `main` is the version it describes now.

## Start here

- **JDK 25**, the latest long-term support (LTS) release. This project is built and tested on JDK 25 only and moves on with the next LTS release.
- Internet access on the first run to download Maven and dependencies
- On Windows, set `JAVA_HOME` to your JDK installation directory

The Maven Wrapper downloads Maven automatically; a separate Maven installation is not required.

Run all tests:
```bash
./mvnw clean test
```

Expected result: `Tests run: 24, Failures: 0, Errors: 0, Skipped: 0` and `BUILD SUCCESS`.

Run one example:
```bash
./mvnw test -Dtest=PrimitiveOverloadTrapTest
```

On Windows, use `.\mvnw.cmd` instead of `./mvnw`, for example:

```powershell
.\mvnw.cmd clean test
```

## What's inside

| File | Shows |
|---|---|
| `main/.../var/Var.java` | `var` is not a reserved keyword, so it is still a legal name |
| `main/.../mechanics/BytecodeParityDemo.java` | `var` compiles to the same bytecode as explicit types |
| `test/.../good/BoilerplateEliminationTest.java` | Removing redundant types |
| `test/.../good/PipelineDecompositionTest.java` | Splitting long stream chains into named steps |
| `test/.../bad/ReadabilityAndScopeTest.java` | Unclear names and wide variable scope |
| `test/.../ugly/IntersectionTypeTrapTest.java` | Mixed `List.of()` arguments infer an intersection type |
| `test/.../ugly/DiamondOperatorTrapTest.java` | `var` with `<>` infers `Object` |
| `test/.../ugly/PrimitiveOverloadTrapTest.java` | `int` literals and the `List.remove(int)` overload |
| `test/.../ugly/CompileTimeTrapTest.java` | Runs javac on snippets to prove which traps compile silently and which are rejected |
| `test/.../mechanics/BytecodeParityTest.java` | Runs javap and asserts both `BytecodeParityDemo` methods compile to identical bytecode |

Each example puts the problem (`BAD`, `TRAP`, `JUNIOR TRAP`) next to the fix (`GOOD`, `FIX`, `SENIOR PATTERN`). `TestMocks` provides simple stand-ins for Selenium and RestAssured so everything runs without a browser or server; don't treat them as a reference for the real APIs.

## How it is tested

Every push to `main` and every pull request runs all the tests on Linux and Windows. `CompileTimeTrapTest` and `BytecodeParityTest` check the compile-time and bytecode claims automatically.

To compare the bytecode yourself:
```bash
./mvnw compile
javap -v -c target/classes/com/acme/mechanics/BytecodeParityDemo.class
```

## About the author

I'm **Stoyan Topchiyski**, a test automation engineer and the creator of [**Kalinka**](https://github.com/topchiyski/kalinka), a free, open source place to learn testing.

Questions, ideas, or something I got wrong? Write to me on [LinkedIn](https://www.linkedin.com/in/stoyan-topchiyski/). All my work and all my accounts are on [my GitHub page](https://github.com/topchiyski).

**More of my repositories**

<p>
  <a href="https://github.com/topchiyski/playwright-maistor"><img src="https://raw.githubusercontent.com/topchiyski/playwright-maistor/main/docs/assets/maistor-banner.svg" width="32%" alt="playwright maistor"></a>
  <a href="https://github.com/topchiyski/istqb-hello-world"><img src="https://raw.githubusercontent.com/topchiyski/istqb-hello-world/main/docs/assets/istqb-hello-world-banner.svg" width="32%" alt="testing hello world"></a>
  <a href="https://github.com/topchiyski/java-httpclient"><img src="https://raw.githubusercontent.com/topchiyski/java-httpclient/main/docs/assets/java-httpclient-banner.svg" width="32%" alt="built-in httpclient"></a>
</p>

## License

This project is licensed under the [MIT License](LICENSE).
