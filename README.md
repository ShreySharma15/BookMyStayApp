# BookMyStay

Java booking use-case exercises. The current main entry point demonstrates
UC12 inventory load/save using a local `inventory.txt`; it is not a complete
interactive booking service. UC1–UC12 branches preserve earlier exercises.

From the repository root, with a JDK on PATH:

```sh
javac -encoding UTF-8 -d build BookMyStay/src/*.java
java -cp build src.BookMyStayApp
```

Run from the repository root to keep the generated `inventory.txt` in its
ignored location. No external dependency manager or database is required.
Existing classes and use-case branches are preserved.
