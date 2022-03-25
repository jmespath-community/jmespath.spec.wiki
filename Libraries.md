# JMESPath Libraries

The JMESPath specification is implemented in various languages. Each list below shows JMESPath libraries as well as the
compliance level. The compliance level is based on which compliance tests the library can pass.

Language    | Name                                                        | Compliance Level
----------- | ----------------------------------------------------------- | ------------------
C++         | [jmespath.cpp](https://github.com/robertmrk/jmespath.cpp)   | Fully compliant
.NET        | [jmespath.net](https://github.com/jdevillard/JmesPath.Net)  |
Elixir      | [ex-jmes](https://github.com/stephan83/ex-jmes)             | Fully compliant
Go          | [go-jmespath](https://github.com/jmespath/go-jmespath)      | Fully compliant
Java        | [jmespath-java](https://github.com/burtcorp/jmespath-java)  | Fully compliant
Lua         | [jmespath.lua](https://github.com/jmespath/jmespath.lua)    | Fully compliant
Javascript  | [jmespath.js](https://github.com/jmespath/jmespath.js)      | Fully compliant
PHP         | [jmespath.php](https://github.com/jmespath/jmespath.php)    | Fully compliant
Python      | [jmespath.py](https://github.com/jmespath/jmespath.py)      | Fully compliant
Ruby        | [jmespath.rb](https://github.com/trevorrowe/jmespath.rb)    | Fully compliant
Rust        | [jmespath.rs](https://github.com/mtdowling/jmespath.rs)     | Fully compliant
TypeScript  | [jmespath-ts](https://github.com/nanoporetech/jmespath-ts)  | Fully compliant

In addition to the JMESPath libraries above, there are a number of miscellaneous JMESPath tools.

Tool                                                                | Description
------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
[jmespath.terminal](https://github.com/jmespath/jmespath.terminal)  | Provides a JMESPath interactive terminal that you can use to evaluate JMESPath expressions as you type. The README in the [github repo](https://github.com/jmespath/jmespath.terminal) shows GIFs of `jpterm` in action.
[jp](https://github.com/jmespath/jp)                                | Provides a JMESPath command line interface called `jp`. This cross platform tool accepts JSON data through stdin or input files, and prints the result of evaluating the JMESPath expression to stdout. This is useful if you\'re writing shell scripts that need to manipulate JSON data.
