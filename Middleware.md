You have three ways to declare middleware 


## Action specific middleware
Action specific middleware is only runned for the specific actions your declare it for, the syntax for this is
```typescript
@addMiddleware([middleware1, middleware2...])
```

## Controller specific middleware
Controller specific middleware is runned for every action in an controller, the controller specific middleware is an property of the base class Controller that is an array. To declare controller specific middleware use the following syntax¨
```typescript
globalMiddleware = [middleware1, middleware2...];
```

## Application specific middleware