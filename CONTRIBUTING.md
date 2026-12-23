# Contributing

1. Open an issue first for a large change.
2. Start your branch from `develop`. Keep one change per pull request.
3. Run the type check before you open the pull request:

   ```bash
   npm ci
   npx tsc --noEmit
   ```

4. If you change `docker-compose.yml`, also run `docker compose config --quiet`.
5. If you change what the stack creates, say so in the pull request and add the
   output of `pulumi preview` when you have an AWS account to run it. Remove
   account numbers and other private values first.

npm is the package manager. Commit `package-lock.json` and no other lockfile.
