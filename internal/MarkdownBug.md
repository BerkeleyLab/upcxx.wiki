# Markdown test file 

This is a test. Do not delete this file.
  
### Shebangs with codehilite shebang with fenced_code (now broken)

Testing basic language mode for C++, 
using the [codehilite](https://python-markdown.github.io/extensions/code_hilite/) Markdown extension that
[BitBucket cloud has always supported](https://support.atlassian.com/bitbucket-cloud/docs/use-wikis-to-store-documents/):

```
#!c++

int main() {
  double x;
  return 0;
}
```

```
#!C++

int main() {
  auto f = []() -> bool { return true; };
  std::vector<int> a;
  for (auto &e : a) { }
  return static_cast<int>(f());
}
```

A python test:

```
#!python

import os

def foo():
    return None

```

This syntax stopped working around Apr 23, 2021, and BitBucket support claims this was intentional/permanent.

# Some working alternatives

Here are some other working alternatives, using different Markdown syntax for the language mode.

Fenced code language attribute:
```c++

int main() {
  double x;
  return 0;
}
```

shebang with 4-space indent code block:

    #!c++
    
    int main() {
      double x;
      return 0;
    }