# Publish a new version of a library to the vcpkg registry

- Make sure that the library sources have been committed and pushed to GitHub.

## Update portfile.cmake

### Option A: use ref
- still in the library source folder, execute `git log` to get the latest ref, and copy it. This is the revision we want to use.

- in `ports/library-name/portfile.cmake`, paste the ref into the `REF` attribute. Save the file.

```
vcpkg_from_github(
    OUT_SOURCE_PATH SOURCE_PATH
    REPO essenius/LibraryName
    REF "7e7f9fb9c10741fc4f41f79d732831b4656f3317"
    SHA512 0
    HEAD_REF main
)
```
### Option B: use tag

- still in the library folder, execute `git tag -a "v0.1.0" -m "version 0.1.0"` and `git push origin v0.1.0`.

- in `ports/library-name/portfile.cmake`, paste the tag into the `REF` attribute. Save the file.

```
vcpkg_from_github(
    OUT_SOURCE_PATH SOURCE_PATH
    REPO essenius/LibraryName
    REF "v0.1.0"
    SHA512 0
    HEAD_REF main
)
```

## Update vcpkg.json
- update the current version in `ports/library-name/vcpkg.json`

```
"version": "0.1.0",
```

## Update baseline.json
 
- Update the current version in `baseline.json`
```
    "library-name": { "baseline": "0.1.0", "port-version": 0 }
```

## Create test folder with vcpkg config files

- As we are using vcpkg in manifest mode, we need to create two files. In a temporary folder, create a file `vcpkg.json` with the following content:
```
{
  "dependencies": [
    {
        "name": "library-name",
        "version>=": "0.1.0"
    }
  ]
}
```
- also create file `vcpkg-configuration.json`. We will fill in the `baseline` value later; we won't use that just yet, but we do need the file to exist: 

```
{
  "default-registry": {
    "kind": "git",
    "baseline": "638b1588be3a265a9c7ad5b212cef72a1cad336a",
    "repository": "https://github.com/microsoft/vcpkg"
  },
    "registries": [
        {
            "kind": "artifact",
            "location": "https://github.com/microsoft/vcpkg-ce-catalog/archive/refs/heads/main.zip",
            "name": "microsoft"
        },
        {
            "kind": "git",
            "baseline": "",
            "repository": "https://github.com/essenius/vcpkg",
            "packages": [ "library-name" ]
        }
    ]
}
```

## Execute a vcpkg install locally to find the right SHA512

- In the temporary folder, run `vcpkg install --overlay-ports=..\vcpkg\ports` (assuming that the temp folder is a sibling of the `vcpkg` folder). That should result in an error message that the hash is wrong. The `--overlay-ports` option tells `vcpkg` to use the local definition of the ports rather than grabbing them from GitHub (this is why we don't need the baseline yet). Copy the value of the actual hash. 

- Paste the hash into the `SHA512` property of `portfile.cmake` (without quotes) that we updated earlier. Save the file.

- Run `vcpkg install --overlay-ports=..\vcpkg\ports` again and now it should build successfully. 

## Make things work remotely

- Now we are going to make things work when using the repo. Commit the `vcpkg` repo.

- In the `vcpkg` folder, execute `git rev-parse HEAD:ports/library-name`, and copy the ref.

- In `versions/l-/library-name.json`, add a version. Paste the ref to the `git-tree` attribute:

```
 {
    "versions": [
      {
        "version": "0.1.0",
        "port-version": 0,
        "git-tree": "629777e928a4e911adb4f53fc14d7c69b3cbb141"
      }  
    ]
  }
```
- Commit `vcpkg` again, and push it to remote.

## Test the install using remote repo

- Execute a `git log` in the `vcpkg` folder and copy the ref. Paste it into the `baseline` attribute of the vcpkg registry in `vcpkg-configuration.json` in the temp folder (quotes needed), and save the file.

- Go back to the temp folder and execute `vcpkg install`. This should now try and download the registry data from GitHub, and succeed as well.
