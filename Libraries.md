The JMESPath specification is implemented in various languages. Each list below shows JMESPath libraries as well as the
compliance level. The compliance level is based on which compliance tests the library can pass and as reported by their respective authors.

- _Fully compliant_: means compliant with respect to the [original version](https://jmespath.org) of JMESPath.
- _JMESPath Community_: means compliant with respect to the new JMESPath Community specifications.

Language    | Name                                                              | Compliance Level
----------- | ----------------------------------------------------------------- | ------------------
C++         | [jmespath.cpp](https://github.com/robertmrk/jmespath.cpp)         | Fully compliant
.NET        | [jmespath.net](https://github.com/jdevillard/JmesPath.Net)        | ![](https://img.shields.io/badge/JMESPath%20Community-100%25-yellowgreen)
Elixir      | [ex-jmes](https://github.com/stephan83/ex-jmes)                   | Fully compliant
Go          | [go-jmespath](https://github.com/jmespath-community/go-jmespath)  | ![](https://img.shields.io/badge/JMESPath%20Community-100%25-yellowgreen)
Java        | [jmespath-java](https://github.com/burtcorp/jmespath-java)        | Fully compliant
Lua         | [jmespath.lua](https://github.com/jmespath/jmespath.lua)          | Fully compliant
Javascript  | [jmespath.js](https://github.com/jmespath/jmespath.js)            | Fully compliant
PHP         | [jmespath.php](https://github.com/jmespath/jmespath.php)          | Fully compliant
Python      | [python-jmespath](https://github.com/jmespath-community/python-jmespath)  | ![](https://img.shields.io/badge/JMESPath%20Community-100%25-yellowgreen)
Ruby        | [jmespath.rb](https://github.com/trevorrowe/jmespath.rb)          | Fully compliant
Rust        | [jmespath.rs](https://github.com/mtdowling/jmespath.rs)           | Fully compliant
TypeScript  | [typescript-jmespath](https://github.com/jmespath-community/typescript-jmespath)        | ![](https://img.shields.io/badge/JMESPath%20Community-100%25-yellowgreen)

In addition to the JMESPath libraries above, there are a number of miscellaneous JMESPath tools.

|Tool|Description|
|---|---|
|[jmespath.terminal](https://github.com/jmespath-community/jmespath.terminal)|Provides a JMESPath interactive terminal that you can use to evaluate JMESPath expressions as you type. The README in the [github repo](https://github.com/jmespath-community/jmespath.terminal) shows GIFs of `jpterm` in action.|
|[jp](https://github.com/jmespath-community/jp)|Provides a JMESPath command line interface called `jp`. This cross platform tool accepts JSON data through stdin or input files, and prints the result of evaluating the JMESPath expression to stdout. This is useful if you\'re writing shell scripts that need to manipulate JSON data.|
