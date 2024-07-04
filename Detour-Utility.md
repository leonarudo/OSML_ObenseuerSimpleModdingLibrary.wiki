## Detour Utility
A Detour Utility Library from [tryfinally.dev](https://tryfinally.dev/detours-redirecting-csharp-methods-at-runtime)

### Functions
- **MethodInfoForMethodCall:** Returns the get accessor MethodInfo obtained from a method call expression
- **MethodInfoForGetter:** Returns the get accessor MethodInfo obtained from a property expression
- **MethodInfoForSetter:** Returns the set accessor MethodInfo obtained from a property expression
- **TryDetourFromTo:** Trys to *redirect* the src function to the dst function