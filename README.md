# React Native iOS build without a Mac

A plain React Native app that builds for iOS from Windows or Linux, with its Jest tests run on a Mac, with [box](https://xenoci.com/?ref=gh-react-native-ios-without-mac). The app itself is what the React Native generator makes; nothing in it is specific to box.

## One line

```bash
box build --platform ios
```

A plain React Native app made with `@react-native-community/cli init`. box installs the JavaScript packages and CocoaPods on the Mac; you do not upload `node_modules` or Pods.

## Try it

```bash
curl -fsSL https://xenoci.com/install.sh | sh   # Windows and other installs: docs.xenoci.com
box login                                       # GitHub sign-in
git clone https://github.com/Xeno-CI/react-native-ios-without-mac && cd react-native-ios-without-mac
box build --platform ios
box exec -- sh -c 'npm install && npx jest'      # the app's tests are Jest tests; it has no XCTest target for box test
```

box sends the folder to a real Mac, builds it and returns the log, with each error as file and line. Your first GitHub sign-in adds $10 of credit, valid for 1 year. iOS time is $0.05 per started minute ([pricing](https://docs.xenoci.com/reference/pricing)).

## GitHub Actions on a box Mac

[`.github/workflows/ios.yml`](.github/workflows/ios.yml) is an ordinary macOS workflow. The only box part is:

```yaml
runs-on: xenoci
```

Connect once with `box ci connect --personal` or `box ci connect --org` ([guide](https://docs.xenoci.com/ci/github)). The workflow starts only by hand, so forks do not queue jobs.

## More

- [Guide: React Native iOS without a Mac](https://docs.xenoci.com/guides/react-native-ios-without-mac)
- [All examples](https://github.com/Xeno-CI/box-examples)
- [Agent plugins and MCP server](https://github.com/Xeno-CI/box-cli)

MIT licensed.
