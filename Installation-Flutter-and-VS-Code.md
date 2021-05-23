# 1. ## Installation Flutter and VS Code on Windows

[flutter dev](https://flutter.dev/docs/get-started/install)
[latest release](https://flutter.dev/docs/development/tools/sdk/releases)

# 2.## Extract the zip file and place the contained flutter in the desired installation location for the Flutter SDK (for example, C:\src\flutter).

No special characters like "C:\src\flutter_windows_2.0.3-stable (3)\flutter"

### Update your path
If you wish to run Flutter commands in the regular Windows console, take these steps to add Flutter to the PATH environment variable:
From the Start search bar, enter ‘env’ and select Edit environment variables for your account.
Under User variables check if there is an entry called Path:
If the entry exists, append the full path to flutter\bin using ; as a separator from existing values.
If the entry doesn’t exist, create a new user variable named Path with the full path to flutter\bin as its value.

### Run flutter doctor
From a console window that has the Flutter directory in the path (Powershell), run the following command to see if there are any platform dependencies you need to complete the setup or wait for after the VS code installation:
`flutter doctor`


## Install the Flutter and Dart plugins

1. Start VS Code.
2. Invoke View > Command Palette….
3. Type “install”, and select Extensions: Install Extensions.
4. Type “flutter” in the extensions search field, select Flutter in the list, and click Install. This also installs the required Dart plugin.


## Validate your setup with the Flutter Doctor

1. Invoke View > Command Palette….
2. Type “doctor”, and select the Flutter: Run Flutter Doctor.
3. Review the output in the OUTPUT pane for any issues. Make sure to select Flutter from the dropdown in the different Output Options.

