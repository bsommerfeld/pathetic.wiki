This is an interface for executing logic in the limbo state: After the Factory creates the Pathfinder, but before it hands it to you.

It allows you to wire up internal components that are too complex for the standard Configuration Builder.

---
### When to use this

- Dependency Injection: You need to inject services into your processors after creation.

- Auto-Discovery: You want to scan your configuration and automatically register Listeners or Hooks based on what processors are present.

- Complex Wiring: You need Component A to know about Component B, but both are created dynamically.
