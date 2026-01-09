Every single functionality was tested both manually and with Clojure tests. Using REPL, the quick trial and error helped expedite my developing process as I could immediately see what was happening as I was typing my logic.

The tests are basic Clojure tests that are used in tandem with Kaocha. This allows for quick testing when Clojure CLI is available with command `clj -M:test`, that runs all the tests at once. It also allows for focused testing of a namespace with --namespace `name of namespace`.

All the tests have passed and helped clean up my code of overuse of global variables