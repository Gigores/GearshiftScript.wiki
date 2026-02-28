This is an example of basic embedding:
```java
public class Main {
    static final Lexer lexer = new Lexer();
    static final Parser parser = new Parser();
    static final Interpreter interpreter = new Interpreter();
    static final Path path = Paths.get("your/script.gr");

    public static void main(String[] args) {
        var content = Files.readString(path);
        var tokens = lexer.perform(path.toString(), content);
        var nodes = parser.perform(tokens.toArray(Token[]::new), path.toString());
 
        var globals = interpreter.getDefaultScope();
        globals.declare("onEvent", new FunctionValue() {
            @Override
            public GearshiftValue call(List<GearshiftValue> args, String file, int line) {
                checkArgs("onEvent", agrs, 2, file, line);
                // do your stuff
            }
        });
        // or use globals.forceAssign() if the value is already present to override it

        interpreter.perform(nodes, globals);
    }
}
```