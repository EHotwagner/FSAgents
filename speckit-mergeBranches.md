Squash-merge all feature branches into master, pack NuGet packages, and push.

## Steps

1. **Identify feature branches**: Run `git branch` to list all local branches. Every branch that is NOT `master` or `main` is a feature branch.

2. **Switch to master**: `git checkout master`

3. **Squash-merge each feature branch**: For each feature branch:
   - Run `git merge --squash <branch>`
   - Commit with message: `Merge <branch> (squash)`
   - After successful commit, delete the branch: `git branch -D <branch>`

4. **Push to GitHub**: `git push origin master`

5. **Auto-increment version and pack**: For each `.fsproj` file that produces a NuGet package (has a `<PackageId>` or `<IsPackable>true</IsPackable>`):
   - Read the current `<Version>` from the `.fsproj` (e.g. `1.2.3`)
   - Increment the **patch** version by 1 (e.g. `1.2.3` -> `1.2.4`)
   - Update the `<Version>` element in the `.fsproj`
   - Run `dotnet pack -c Release -o ~/.local/share/nuget-local`
   - Commit the version bump: `Bump <PackageId> to <new version>`
   - Push the version bump commit

6. **Clear NuGet caches so FSI picks up new versions**: FSI caches resolved packages and will NOT see new versions without this.
   ```
   dotnet nuget locals http-cache --clear
   dotnet nuget locals global-packages --clear
   ```

## Important notes

- Always increment the version number. FSI `#r "nuget:..."` uses NuGet's HTTP cache which ignores new content published under the same version.
- Clearing both `http-cache` and `global-packages` ensures `#r "nuget:PackageName"` resolves the latest version on next use.
- If a `.fsproj` has no `<Version>` element, add `<Version>0.1.0</Version>` to the first `<PropertyGroup>` before incrementing.
- If merge conflicts occur during squash-merge, stop and ask the user to resolve them before continuing.
