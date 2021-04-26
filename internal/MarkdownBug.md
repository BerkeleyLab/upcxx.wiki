This is a test. Do not delete this file.
  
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

This stopped working around Apr 23, 2021.