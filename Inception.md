# Inception

## Goals
Show differences between two environments
  * Highlight when they are the same
  * Highlight what is intentionally different
Works across orgs and spaces (more difficult)
Learn more Go-lang, specifically TDD
Follow UNIX diff conventions
VCAP variables (potentially)

## Anti-goal
Diffing apps across orgs and spaces

## Integrations
CF CLI plugin system

## User stories
_As a developer_
When both apps exist
And environments are the same

```
cf env-diff <app1> <app2> 
=> "environments are the same"
```

And app1 has FOO=bar env var
And app2 has FOO=qux env var

```
cf env-diff <app1> <app2> 
-FOO=bar
+FOO=qux
```

And apps don't exist

```
cf env-diff <app1> <app2> 
=> "App 1 does not exist"
=> "App 2 does not exist"
```