- **Indexed:** Evaluates resource types that support tags and locations. Commonly used for tag policies.

- **All:** Evaluates all resource types, including those that don't support tags or locations.


**Exam tip:** Use `Indexed` for tag enforcement policies to avoid flagging resource types that cannot support tags.

`mode` controls which resource types/properties are evaluated, e.g. `All` or `Indexed`.