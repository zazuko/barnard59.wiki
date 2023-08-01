The process of integrating barnard packages to the monorepo is simple

For a hypothetical package `barnard59-foobar`

1. Install [`filter-repo`](https://github.com/newren/git-filter-repo)
2. Fresh-clone the original repository (assuming `/path/to/barnard59-foobar`)
2. Use it to rewrite history by moving all sources to `package/foobar` and renaming tags
   ```
   git filter-repo --to-subdirectory-filter packages/foobar --tag-rename v:barnard59-foobar@ --force
   ```
3. Remove unwanted files. At least `.github`, `yarn.lock/package-lock.json`
3. Adjust `package.json`. Typically all it takes is to remove some dev dependencies and shared config (`lint-staged`, etc), and correct metadata
3. Commit
4. Merge into a branch of barnard59
   ```
   git checkout -b migrate-foobar
   git remote add foobar /path/to/barnard59-foobar
   git fetch foobar
   git merge foobar/master --allow-unrelated-histories
   npm i
   ```
4. `npm run lint -- --fix`
4. Ensure `npm run test` succeeds
4. Add package to [test matrix](https://github.com/zazuko/barnard59/blob/master/.github/workflows/ci.yaml#L11)
4. Add package to README
5. `git push --follow-tags`
5. Create PR
6. Transfer open issues
6. Change the README to link to monorepo
7. Archive original repo