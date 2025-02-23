> [!IMPORTANT] 
> Any command executed here should be executed in the `daytistics` folder (the root of the Flutter app).

## Code Analysis

```shell
# Run all linters and code analyzers
make analyze-all
```

```shell
# Run linters and code analyzers for the Flutter app
make analyze-flutter
```

```shell
# Run linters and code analyzers for the Supabase functions backend
make analyze-supabase
```

## Manual Testing

> [!NOTE] 
> Due to our low automatic test coverage, we are currently forced to rely heavily on manual testing. We structure the app into different sections. With a single pull request, only the changed sections need to be checked, before a release, all of them.

### Conversations

### Details

### Authentication

### Profile

## Automated Testing

> [!IMPORTANT] 
> Running the tests without a running Edge Function instance may result in errors.

```shell
# Run all tests
make test-all
```

```shell
# Run tests for the Flutter app
make test-flutter
```

```shell
# Run tests for the Supabase functions backend
make test-supabase
```
