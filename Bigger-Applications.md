if you are working in a big application that has many files and many routes you can use this wat to include the files.

## Example in libraries way
- create file `main.dart` with:

```dart
library main;

import "package:cruky/cruky.dart";
import "./otherfile.dart";

void main() async {
    Cruky cruky = Cruky();
    cruky.lib(#otherfile); // library name
    await cruky.bind();
    cruky.serve();
}
```

- create `otherfile.dart` with:

```dart
library otherfile;

// your routes here
```