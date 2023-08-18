### Parchment

- Update `CHANGELOG.md`
- Update `pubspec.yaml`
  ```yaml
  version: x.y.z
  ```

### Fleather
- Update `CHANGELOG.md`
- Update `pubspec.yaml`, change version and use new *pub.dev* `Parchment` dependency
  ```yaml
  version: x.y.z
  ...
  dependencies:
    parchment: ^x.y.z
  ```
- Update `README.md` in the *Get started* section
  ```markdown
  ## Get started
  Add Fleather to your dependencies.
  ```yaml
  dependencies:
    flutter:
      sdk: flutter
    fleather: ^x.y.z
  ```
### Publishing

- Run `dart pub publish --dry-run` to check everything is ok
- If everything is fine, run `dart pub publish`
- Once published, revert Parchment dependency in Fleather's `pubspec.yaml` to local
  ```yaml
  dependencies:
    parchment: 
      path: ../parchment
  ```