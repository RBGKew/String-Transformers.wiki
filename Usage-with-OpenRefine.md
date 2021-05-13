# Using **String Transformers** with OpenRefine.

## Installation

1. Download and install [OpenRefine](http://www.openrefine.org/).
2. [Download the String Transformers JAR](https://repo1.maven.org/maven2/org/kew/rmf/string-transformers/0.2.1/string-transformers-0.2.1.jar)
and [Apache Commons-Lang3 JAR](https://repo1.maven.org/maven2/org/apache/commons/commons-lang3/3.3.2/commons-lang3-3.3.2.jar)
3. Put both JAR files in OpenRefine's `webapp/extensions/jython/module/MOD-INF/lib` directory
4. (Re)start OpenRefine.

## Usage

1. Import your data into OpenRefine.
2. Select the heading of the column you wish to transform and choose _Edit column_ → _Add column based on this column…_
3. Select _Jython_ from the _Language_ dropdown
4. Use an expression like this:
```python
from org.kew.rmf.transformers import CapitalLettersExtractor

cle = CapitalLettersExtractor()
return cle.transform(value)
```
5. Click _OK_!

[[string-transform-authors.png|align=center]]

A full list of all Transformers is in the [API Documentation](https://rbgkew.github.io/String-Transformers/apidocs/0.2.0/overview-tree.html).
