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
- [ ] Users can send messages **without** a previous conversation context
- [ ] Users can send messages **with** a previous conversation context
- [ ] Users can view their conversations using the corresponding modal
- [ ] User can delete conversations
- [ ] When the user sends his first message, he's asked if he wants to enable conversation analytics.


### Details
- [ ] Users can open the details view without any issues
- [ ] Users can create activities
- [ ] Users can edit activities
- [ ] Users can delete activities
- [ ] Users can rate their wellbeing

### Authentication
- [ ] Users can login as guest
- [ ] Users can login via Apple (Apple only)
- [ ] Users can login via Google (Google only)
- [ ] After the first authentication, the onboarding is shown

### Profile
- [ ] Users can update each settings field
- [ ] Users can logout
- [ ] The redirects are working
- [ ] Users can delete their accounts
- [ ] Users can request a data export

## Automated Testing

> [!IMPORTANT] 
> Running the tests without a running Edge Function instance may result in errors. You can run the functions using the `make run-functions` command.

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
