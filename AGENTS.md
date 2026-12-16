# Repository guidance

## Keep intact

Keep this as a minimal historical Atom template. Do not assume the old package registry still works; distinguish local template validation from publishing and never require a real API token for tests.

## Verify changes

Parse `package.json` locally and check the changed fields against the README. For instruction changes validate the flow in a throwaway copy; do not run the publish command.

## Finish the task

State the intended result, scope and acceptance check before changing behavior. Use the smallest diff that satisfies the check. If one approach is blocked, try an in-scope alternative and report exactly what remains unverified. Use long runs only with a measurable finish line and a time limit.
