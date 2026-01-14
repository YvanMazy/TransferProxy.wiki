# 🔌 Contribution
Contributions are highly encouraged! Whether it's through raising issues or submitting pull requests. Forks are even recommended to best adapt TransferProxy to your server. The project was designed to make it easy to modify certain parts.
Note, however, that for typical use of the project, using the [plugin system](https://github.com/YvanMazy/TransferProxy/wiki/Plugins) is appropriate.

# 🛠️ How to build from source

1. Fork or clone the repository
2. Open the project in your IDE
3. Run the Gradle task `shadowJar copyjar`

The final jar will be located in the `build` folder at the root of the project.

# 🧪 Running tests
After making changes to the project, it is recommended to run tests to verify that no mechanics have been broken.

1. Run unit tests: Run the Gradle task `test`.
2. Run integration tests: Run the Gradle task `integrationTest`.

Integration tests are more resource-intensive and may require downloading game files, which can take time if you have a poor internet connection.

If you haven't encountered any errors, then you are ready to apply changes to the project.
Otherwise, feel free to post an issue [here](https://github.com/YvanMazy/TransferProxy/issues).

⭐ If you're interested in the project, please leave a star to show your support. It's through contributions like these that the project is able to exist and thrive.