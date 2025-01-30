# Contributing to Expo Google Nearby Connections SDK Module

We welcome contributions to improve the Expo Google Nearby Connections SDK module! Whether it's bug fixes, new features, or documentation improvements, your help is appreciated. Please follow the guidelines below to ensure a smooth contribution process.

## Code of Conduct

We are committed to creating a welcoming and inclusive environment for all contributors. By participating in this project, you agree to:

Be respectful, kind, and considerate in your interactions with others.
Provide constructive feedback, and engage with others in a positive and professional manner.
Respect different perspectives and avoid discriminatory, offensive, or harmful language and behavior.
Assume good intentions and be open to resolving conflicts respectfully.
Focus on the code, not the person, when discussing issues or reviewing pull requests.

If you encounter unacceptable behavior or have concerns about someone’s conduct, please report it to the maintainers. We take all reports seriously and will work to address the situation promptly.

## Bug report

If you encounter a bug, please follow these steps to report it:

1. Search the issues to check if the bug has already been reported.
2. If the issue is new, click on "New Issue" and provide the following:
    * A clear description of the bug and steps to reproduce it.
    * Your environment details (Expo version, SDK version, Android/iOS version).
    * Any error messages or logs that might help us investigate the issue.

## Feature Requests

We are open to new features! If you have an idea for an enhancement, please:

1. Search the issues to see if someone has already proposed it.
2. If not, create a new issue with the following:
    * A clear description of the feature and why it would be useful.
    * Any additional information or context (e.g., use cases or user stories).

## Submitting Code

To submit a code change, please follow these steps:

1. Fork the repository and clone it to your local machine.
2. Create a new branch for your work. Name it something descriptive (e.g., feature/add-connection-status or fix/handle-null-arguments).
3. Make your changes:
    * Add or modify code in the appropriate files.
    * Make sure your code follows the project’s [style guide](https://github.com/fabrizioiacobucci/expo-googlenearby-connection/wiki/Contributing.md#style-guide).
    * Write or update tests to cover your changes.
4. Test your changes to ensure that everything works correctly.
5. Commit your changes with a clear, descriptive message.
6. Push your branch to your forked repository.

## Development Setup

To get started with development, you’ll need the following tools:

1. Node.js: Make sure you have the latest stable version installed.
2. Expo CLI: Install it globally with npm install -g expo-cli.
3. Android Studio or Xcode: To test your changes on Android or iOS simulators/emulators.

## Clone the repository
```bash
git clone https://github.com/fabrizioiacobucci/expo-googlenearby-connection.git
cd expo-google-nearby-connection
npm install
```

## Testing Your Changes

To test your changes locally:

1. Run expo start to launch the development server.
2. Test your module by linking it to a test Expo project or by using a sample app.

Make sure to test your changes on both Android and iOS if applicable, as the behavior of Nearby Connections might differ between platforms.
Pull Request Guidelines

When submitting a pull request (PR), please make sure your changes meet the following guidelines:

1. Clear commit messages: Describe what and why the changes are made.
2. Related issues: Reference any related issues (e.g., Fixes #123).
3. Passing tests: Ensure that all tests pass and that your changes don’t break existing functionality.
4. Documentation: Update any relevant documentation, including the README or Wiki pages, if necessary.
5. Squash commits: If your pull request contains multiple commits, squash them into one commit before merging.

## Style Guide
* JavaScript/TypeScript: Follow Airbnb's JavaScript style guide.
* Expo SDK Conventions: Follow the conventions set by the Expo team for modules.
* Comments: Write clear, concise comments where necessary to explain complex code.
* Code Formatting: Use Prettier to format your code automatically.Contributing to Expo Google Nearby Connections SDK Module