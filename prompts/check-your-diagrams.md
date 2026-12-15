# Check your diagrams

Find what's missing or wrong, once the diagrams are in your README.

```text
Compare the architecture diagrams in my README with the code and the config in this repository.

Data flow
1. Which devices, servers, services, files, libraries or Web APIs play a role in the main interaction but are missing from the diagram?
2. What is in the diagram but not in the code, or named differently (files, functions, tables, events)?
3. Does each numbered step match what the code really does, in that order? Name the file and function for each step.
4. Is there a step back to the person, showing what they see?

Deployment
5. Does each part have a host, and does the diagram show how the code gets there (git push, build command, Arduino IDE, migrations)?
6. Do the build commands, start commands and environment variables match package.json and the config files?
7. Is any secret (API key, password, .env file) committed to the repository?

Don't redraw the diagrams. Only list the differences, with a reference to the file.
```

[← Back to the README](../README.md)
