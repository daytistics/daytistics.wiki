This wiki serves as documentation to ensure a smooth development process for all contributors. But in order to develop, you need a functioning development environment. Let's set it up!

## Pre-Requirements
- Flutter > 3.27.1 (completed `flutter doctor`)
- Dart > 3.6.0
- Java 21
- For iOS development: a MacBook
- Recommended Editor: VS Code

## Clone the Repository
```sh
git clone git@github.com:daytistics/daytistics.git
```

## Install Flutter Dependencies
```sh
cd daytistics/daytistics && flutter pub get
```

## Install Supabase
Our backend is powered by [Supabase](https://supabase.com). Supabase offers a CLI for local development. You can find instructions on how to download the CLI in the [official documentation](https://supabase.com/docs/guides/local-development/cli/getting-started?queryGroups=platform&platform=npx). 

After installing the CLI, you run the following command to start your local development instance. This command starts your local instance and applies the migrations. It's important to execute the command in the `daytistics/daytistics` folder.
```sh
supabase start
```


This command should produce the following output. Make a note of the yellow highlighted parts. You will need them later for environment variables.
```diff
Stopped services: [supabase_realtime_daytistics supabase_storage_daytistics supabase_imgproxy_daytistics supabase_pooler_daytistics]
supabase local development setup is running.

!         API URL: http://127.0.0.1:54321
     GraphQL URL: http://127.0.0.1:54321/graphql/v1
          DB URL: postgresql://postgres:postgres@127.0.0.1:54322/postgres
      Studio URL: http://127.0.0.1:54323
    Inbucket URL: http://127.0.0.1:54324
      JWT secret: super-secret-jwt-token-with-at-least-32-characters-long
!        anon key: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZS1kZW1vIiwicm9sZSI6ImFub24iLCJleHAiOjE5ODM4MTI5OTZ9.CRXP1A7WOeoJeXxjNni43kdQwgnWNReilDMblYTn_I0
service_role key: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZS1kZW1vIiwicm9sZSI6InNlcnZpY2Vfcm9sZSIsImV4cCI6MTk4MzgxMjk5Nn0.EGIM96RAZx35lJzdJsyH-qQwv8Hdp7fsn3W0YpN81IU
```