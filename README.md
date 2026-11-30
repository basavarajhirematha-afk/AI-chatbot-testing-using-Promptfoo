# NoMiss Chatbot QA Project

## 1. What this project is

This project uses Promptfoo to perform automated testing and evaluate the responses of the NoMiss chatbot using locally running AI models through Ollama.

## 2. How to set up

Follow Section 4 (Set Up Your Computer):

1. Install VS Code and optionally the YAML extension by Red Hat.
2. Install Node.js 22.22.0 or newer (Node.js 24 LTS recommended).
3. Install Git.
4. Install Ollama.
5. Download the AI model:

   ```bash
   ollama pull llama3.2
   ```

6. Verify the model:

   ```bash
   ollama list
   ```

7. Run a smoke test:

   ```bash
   ollama run llama3.2
   ```

8. Install and run Promptfoo using the commands in Section 10.
    npm install -g promptfoo

## 3. How to run the tests

Open the terminal inside the project folder.

### Run the test suite and save results

```bash
npx promptfoo@latest eval -o results/v1-run1.json
```

- Runs all 21 configured test cases.
- Displays the evaluation results in the terminal.
- Saves the results in `results/v1-run1.json`.

### View test results in the browser

```bash
npx promptfoo@latest view
```

The evaluation results usually open at:

http://localhost:15500

### Run tests again with fresh replies

After making changes to the bot, use:

```bash
npx promptfoo@latest eval --no-cache -o results/v1-run2.json
```

The `--no-cache` flag ensures that Promptfoo generates fresh replies instead of reusing cached responses.

### Save your work using Git

```bash
git add .
git commit -m "Add bot v1, test suite and first results"
```

## 4. Where to find results and reports

| File / Folder | Purpose |
|---|---|
| `results/v1-run1.json` | First test execution results |
| `results/v1-run2.json` | Second test execution results after changes |
| `promptfooconfig.yaml` | Contains test cases, prompts, providers and assertions |
| `docs/` | Project documentation |
| `.gitignore` | Specifies files and folders Git should ignore |

### Understanding test results

| Result | Meaning |
|---|---|
| Green cell | All assertions passed |
| Red cell | At least one assertion failed |
| Row | Represents one test case |
| Clicking a cell | Shows the chatbot reply and failed assertions |
| Pass rate | Percentage of tests that passed |

### First-run expectations

Some failures are normal when testing a local AI model.

Record the results before making any changes.

| Run | Bot version | Total | Passed | Failed | Pass rate | Report |
|---|---|---|---|---|---|---|
| 1 | v1 | 21 | — | — | — | `results/v1-run1.json` |

Analyse the failures before changing the chatbot or test cases. Refer to Section 11 for failure analysis.