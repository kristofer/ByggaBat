# ByggaBat

A small Go, SQLite, and HTMX prototype for Python and Go code-reading practice. Students can work through seeded flawed examples in diagnose, Socratic tutor, and code-review modes. Instructors can inspect the bug bank and recent student work, view answer notes, and generate a calibrated variant from a reference solution.

## Run locally

Requirements: Go 1.24+ and a C compiler (the SQLite driver uses CGO).

```sh
export ANTHROPIC_API_KEY=your-api-key
go run .
```

Open [http://localhost:8080](http://localhost:8080). The database is created as `byggabat.db`; set `DATABASE_PATH`, `PORT`, or `LISTEN_ADDR` to override the defaults. The server binds to localhost by default. `ANTHROPIC_MODEL` can override the default `claude-haiku-4-5` model.

The app seeds three beginner examples and five medium exercises for each language. Choose Python or Go in **Student profile** and save the preference to show that language's exercises. Python is the default. The profile is stored in SQLite and associated with this browser by a cookie; it is not a login and does not follow a student across browsers or devices. Clearing the cookie loses access to that profile. Diagnose, tutor, review, and exercise generation use the Anthropic Messages API. Attempts are saved for the instructor view at `/instructor`. The prototype has no authentication; run it only in a trusted local environment and configure a valid Anthropic API key for AI features.

Evaluation requests (diagnose, tutor, and review) include a preamble and postamble that constrain the model to assessing reasoning about the current exercise and treat submitted content as untrusted data. The defaults are maintained as `defaultEvaluationPromptPreamble` and `defaultEvaluationPromptPostamble` in `anthropic.go`; set `EVALUATION_PROMPT_PREAMBLE` or `EVALUATION_PROMPT_POSTAMBLE` to override them for deployment. These additions are prompt-level safeguards, not a guarantee against prompt injection. Exercise generation does not use these evaluation boundaries.

## Import problems

In the instructor workspace, select Python or Go when generating an exercise and provide reference code in that language. Alternatively, upload a `.json` file containing an array of problems. Each problem must have a unique `title`, `level`, positive integer `week`, `skill`, `prompt`, `code`, `hint`, and `solution`. Set `language` to `Python` or `Go`; if omitted it defaults to `Python` for compatibility with existing imports. For example:

```json
[
  {
    "title": "An empty ratings list",
    "language": "Python",
    "level": "Beginner",
    "week": 1,
    "skill": "Lists and edge cases",
    "prompt": "Explain why this function fails for an empty list.",
    "code": "def average(ratings):\n    return sum(ratings) / len(ratings)",
    "hint": "What is the length of an empty list?",
    "solution": "Check for an empty list before dividing."
  }
]
```

Imports are limited to 1 MB. Titles identify problems: importing a title that already exists skips it without changing the existing problem, so re-uploading a file is safe.

Existing databases are migrated on startup: exercises without a language are
marked Python, and existing attempts are retained.

## Run with Docker

Requirements: Docker with the Compose plugin.

```sh
export ANTHROPIC_API_KEY=your-api-key
docker compose up --build
```

Open [http://localhost:8080](http://localhost:8080). Compose stores the SQLite database in the persistent `byggabat-data` volume. To stop the app, run `docker compose down`; the database remains. The app listens on all container interfaces, while Compose publishes it only on the Docker host's loopback interface. Without an API key, the app still starts, but AI features cannot respond.

## Switching roles

Use **Instructor mode** in the header to open the instructor workspace. From there, choose **Act as student** to return to the student practice view; the same links are available from the exercise pages. This is a navigation convenience, not authentication: instructor pages and answer notes are available to anyone who can access the app.

## Use cases and roadmap

See [ROADMAP.md](ROADMAP.md) for current use cases, future use-case candidates, and deployment/product gaps to guide refinement.

## Tests

```sh
go test ./...
```
