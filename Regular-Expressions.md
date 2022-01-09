Regular Expressions are constructed from nodes of the following types:

- Text nodes to match a single position within a source lexeme which supports any combination of Unicode character codes, ranges and Unicode categories: 

``` C#
Rex.Char('r');
Rex.Char(@"a-z0-9");
Rex.Char(@"\u{0|10-ff|ccc|10000-10FFFF}");
Rex.Char(@"\p{Cc|Cf|Cn|Co|Cs|C|Ll|Lm|Lo|Lt|Lu|L|Mc|Me|Mn|M|Nd|Nl|No|N|Pc|Pd|Pe|Po|Ps|Pf|Pi|P|Sc|Sk|Sm|So|S|Zl|Zp|Zs|Z}");
Rex.Char(@"\a\b\t\r\n\v\f\\");
```

There is also a convenient way to configure a match for any character (or any set in general) excluding specific characters, ranges or categories:
