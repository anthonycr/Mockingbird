# CHANGELOG

## 3.6.0 *(10 December 2026)*
- Avoid adding the core dependency to `androidTestImplementation` when `androidTest` is disabled.
- Removed deprecated multiplatform targets.
- Updated Kotlin to 2.5.0

## 3.5.0 *(7 November 2026)*
- Plugin now only adds the core dependency to a configuration if it exists.
- Updated Kotlin to 2.4.21

## 3.4.0 *(10 September 2026)*
- Updated Kotlin to 2.4.20

## 3.3.0 *(16 June 2026)*
- Updated Kotlin to 2.4.0

## 3.2.0 *(8 April 2026)*
- Updated Kotlin to 2.3.20

## 3.1.0 *(10 January 2026)*
- Changed: `core` dependency is now automatically added by the Gradle plugin.
- Added: Multiplatform targets for iOS, macOS, tvOS, watchOS, Wasm, NodeJS, MingGW, and Linux.
- Fixed: Mockingbird now specifies that default parameters are not supported and reports the offending code, instead of throwing unclear error.
- Fixed: Test failures in Android Robolectric tests caused by classloader order issues.

## 3.0.1 *(5 January 2026)*
- Fix issue with Mockingbird compiler not running when applied to a project with multiple test compilation variants (i.e. Android projects).

## 3.0.0 *(3 January 2026)*
- Redesigned Mockingbird as a Kotlin compiler plugin.
- Removed: Dependency on Kotlin Symbol Processing (KSP).
- Removed: `@Verify` annotation, only `fake` function is required now.
- Added: Mockingbird Gradle plugin `id("com.anthonycr.plugins.mockingbird") version "3.0.0"`

## 2.3.0 *(1 November 2025)*
- Standardize error messaging in assertions so that the Intellij test runner can perform diffing of parameters and function names.

## 2.2.0 *(27 October 2025)*
- Support `internal` interfaces and classes.
- Updated Kotlin to 2.2.21
- Updated KSP to 2.3.0

## 2.1.0 *(23 May 2025)*
- Updated KotlinPoet to 2.2.0
- Updated Kotlin to 2.1.21

## 2.0.0 *(15 April 2025)*
- Simplified support for parameter verification that no longer requires function references and instead allows matchers to be passed as arguments.

## 1.7.0 *(26 March 2025)*
- Improve error message when `fake` function is used without properly applying the `kspTest` dependency.

## 1.6.0 *(17 March 2025)*
- Add support to verifying abstract functions in abstract classes with zero argument constructors.

## 1.5.0 *(11 March 2025)*
- Fix issues with incremental compilation not triggering reprocessing.

## 1.4.0 *(2 March 2025)*
- Improve error logging to include the file location in the logs.

## 1.3.1 *(22 December 2024)*
- Lower the Kotlin language version from 2.1 to 2.0 to permit compatibility with older projects.

## 1.3.0 *(17 December 2024)*
- Improve usability by allowing import of `fake` function before it's generated.
- Fix issue where usage of the `fake` function like `val fake = fake<Type>()` would not compile.
- Fix issue where usage of the `fake` function like `val fake = fake(Type::class.java)` would not compile.

## 1.2.0 *(15 September 2024)*
- Add support for `verifyPartial` to allow for verifying only some invocations.

## 1.1.0 *(7 September 2024)*
- Fix issue where lambdas could not be faked.

## 1.0.0 *(5 May 2024)*
- First stable release.
- Removed `times` function since it can be replaced with Kotlin's `repeat` function.
- Added documentation to all public verification functions.

## 0.0.6 *(24 April 2024)*
- Target JVM 11 specifically for the core library to allow for better compatibility.

## 0.0.5 *(24 April 2024)*
- Target JVM 17 toolchain to support inlined bytecode for most consumers.

## 0.0.4 *(24 April 2024)*
- Generate stubbed implementations of non-`Unit` returning functions that just throw exceptions.
- Support generating and verifying `suspend` functions that return `Unit`.

## 0.0.3 *(22 April 2024)*
- Fix issue where interfaces that used `android.util.Pair` would not be verified.

## 0.0.2 *(21 April 2024)*
- Redesign `verifyParams` API to support type safe parameter comparison.

## 0.0.1 *(20 April 2024)*
- Initial version.
