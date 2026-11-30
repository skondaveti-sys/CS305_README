# gradebook-merge

**gradebook-merge** is a Python command-line tool and library for merging Gradescope scores into a learning management system (LMS) gradebook file. It helps instructors verify student matches, review proposed grade changes, and prepare an updated gradebook for upload.

The command-line interface is named **`gbmerge`**. It provides commands for validating input files, merging grades, generating student match reports, and initializing configuration files.

## Table of Contents

1. [Install](#install)
2. [Usage](#usage)
   - [Typical Workflow](#typical-workflow)
   - [CLI](#cli)
   - [Configuration](#configuration)
3. [API](#api)
4. [Maintainers](#maintainers)
5. [Credits](#credits)

## Install

### Requirements

- **Python 3.10 or newer**
- No additional dependencies or input files are required to install the project
- You will provide the LMS gradebook and Gradescope export files when using it.

### Installation

**1. Clone the repository** and navigate to the project directory:

```bash
git clone https://github.com/skondaveti-sys/CS305_README.git
cd CS305_README
```

**2. Install the package:**

```bash
python -m pip install -e .
```

**3. (Optional) Install the development dependencies:**

```bash
python -m pip install -e ".[dev]"
```

**4. Verify the installation:**

```bash
gbmerge --help
```

## Usage

### Available Commands and Their Purposes

The `gbmerge` command-line interface provides the following operations:

| Command | Purpose |
|---|---|
| `gbmerge check` | **Validate input files** and check their compatibility before merging. |
| `gbmerge merge` | **Merge Gradescope scores** into the LMS gradebook file. |
| `gbmerge match-report` | **Generate a student matching report** to help identify and review matches between records. |
| `gbmerge init-config` | **Initialize a configuration file** for a particular grading workflow. |

### Typical Workflow

Follow these steps to prepare and merge grades:

1. **Prepare the input files:** Export the LMS gradebook and Gradescope scores.
2. **Initialize configuration:** Create a configuration file if your workflow requires one.
   ```bash
   gbmerge init-config
   ```
   This creates gbmerge.yml, which you can edit to customize grading policies, late penalties, and other settings. If the default settings work for your course, you can skip this step.
3. **Validate the inputs:** Check the files for compatibility and review student matching.
   ```bash
   gbmerge check --roster roster.csv --exports exports --assignment "Assignment Name"
   ```
   Replace the example filenames and assignment name with your own.
4. **Generate a match report:** Investigate questionable or uncertain student matches.
   ```bash
   gbmerge match-report --roster roster.csv --exports exports
   ```
   Check for unmatched students, unmatched submissions, or ambiguous matches that may need attention.
5. **Merge the grades:** Run the merge command with the appropriate options.
   ```bash
   gbmerge merge --roster roster.csv --exports exports --assignment "Assignment Name" --dry-run
   ```
   If the preview looks correct, run the command again without --dry-run to generate the updated gradebook.
6. **Review the output:** Inspect the updated gradebook carefully before uploading it to the LMS.

### CLI

The examples below show each command with the output it prints. They were run on a small sample course with three students and one Gradescope export, `exports/hw4_scores.csv`.

#### Validate the inputs with `check`

```bash
gbmerge check --roster roster.csv --assignment "Homework 4 (884213)"
```

```text
ok    roster roster.csv: 3 students, 2 non-student rows kept, decoded as utf-8-sig
ok    export exports/hw4_scores.csv: 3 submissions, 2 questions, decoded as utf-8-sig
ok    assignment column 'Homework 4 (884213)': found
ok    matching: 3 of 3 students matched from 3 submissions
ok    policy: policy=standard, 10%/started day, max 3 days then zero, round=half_up
ok    no config file in use; built-in defaults apply. 'gbmerge init-config' writes one

no problems found
```

`check` never writes anything. It is also the only command that confirms the assignment name exists in the roster before using it so always run it first.

#### Preview the merge with `--dry-run`

```bash
gbmerge merge --roster roster.csv --assignment "Homework 4 (884213)" --dry-run
```

```text
assignment column: 'Homework 4 (884213)'
rows in file:      5 (3 students + 2 kept non-student rows)
cells changed:     3 (3 new, 0 overwriting an existing grade)
skipped:           0 students with no submission
late:              1 (1 penalized, 0 exempt)
scored zero:       1
policy:            policy=standard, 10%/started day, max 3 days then zero, round=half_up

changes:
  Tran, Tavi (31402118): (blank) -> 95
  Lee, Jordan (31402119): (blank) -> 70  [1d late, -10]
  Patel, Priya (31402120): (blank) -> 0  [row in Gradescope, no submission]

dry run: nothing written.
```

A dry run does everything except write the file. Read the `changes:` list carefully. In this example, Jordan submitted 20 minutes late and lost 10 points, because the penalty applies per *started* day. Priya never submitted, but Gradescope still has a row for her, so she gets a 0.

#### Write the upload file

When the preview looks right, run the same command without `--dry-run`:

```bash
gbmerge merge --roster roster.csv --assignment "Homework 4 (884213)" --audit-log audit.jsonl
```

The command prints the same summary, then asks before it writes anything:

```text
Write 3 changed grades to upload.csv? [y/N] y
wrote upload.csv (3 changed, 5 rows)
audit log appended to audit.jsonl
```

Any answer other than `y` or `yes` cancels the merge. The `--audit-log` option is optional, but it is the only record of why each score came out the way it did.

#### When something goes wrong: the assignment name

The most common mistake is giving the assignment name without the ID number in brackets:

```bash
gbmerge check --roster roster.csv --assignment "Homework 4"
```

```text
ok    roster roster.csv: 3 students, 2 non-student rows kept, decoded as utf-8-sig
ok    export exports/hw4_scores.csv: 3 submissions, 2 questions, decoded as utf-8-sig
ok    matching: 3 of 3 students matched from 3 submissions
ok    policy: policy=standard, 10%/started day, max 3 days then zero, round=half_up
ok    no config file in use; built-in defaults apply. 'gbmerge init-config' writes one
PROBLEM  no column named 'Homework 4' in roster.csv
    closest matches:
      'Homework 4 (884213)'
      'Homework 3 (884101)'
    (the roster's column name carries an id in brackets, and the match has to be exact)

1 problems, 5 checks passed
```

**How to fix it:** copy the column name exactly as it appears in the roster's header row, ID included, and put it in quotes: `--assignment "Homework 4 (884213)"`.

If you forget the quotes completely , `merge` does not give you a helpful message. It crashes with a long traceback that ends in:

```text
KeyError: 'Homework'
```

That means the shell split the name at the space. Put the whole name in quotes and run `check` again.

### Configuration

Generate `gbmerge.yml` using the initialization command:

```bash
gbmerge init-config
```
Review the configuration carefully before using it for a course. **Grading options must reflect the course's actual grading policies.** For example, do not enable a `drop-lowest` setting unless the course actually uses that grading rule.

## API

The `gbmerge` package exposes functions and classes for loading gradebooks, matching students, applying grading policies, and generating upload files.

### Main Classes

- **`MergeJob`** – Runs the complete gradebook merge workflow.
- **`Gradebook`** – Provides step-by-step control over loading, matching, scoring, and planning.
- **`Roster`**, **`GradescopeExport`** – Represent roster and Gradescope export data.
- **`MatchReport`** – Stores student matching results.
- **`Policy`** – Defines grading rules.
- **`ScoreSheet`** – Stores calculated scores.
- **`UploadPlan`** – Prepares grade changes for export.

### Loading and Configuration

- `load_roster(path)` – Loads a class roster.
- `load_export(path)` – Loads one Gradescope export.
- `load_exports(directory="exports")` – Loads exports from a directory.
- `load_config(path=None)` – Loads configuration settings.
- `find_config(start=".")` – Finds a configuration file.
- `detect_excel_damage(fieldnames, rows)` – Checks for possible spreadsheet formatting damage.

### Matching Students

- `match_students(roster, exports, ...)` – Matches roster entries to Gradescope submissions.
- `parse_match_on(value)` – Parses matching strategies.
- `explain_unmatched(report, roster)` – Explains unmatched students.

### Grading Policies

- `apply_policy(roster, report, policy=None, ...)` – Applies grading rules.
- `late_days(lateness_seconds, grace_minutes=0.0)` – Calculates billable late days.
- `apply_rounding(value, mode="half_up", places=2)` – Rounds a score.
- `drop_lowest_questions(question_scores, count)` – Drops the lowest question scores.
- `register_policy(name, fn=None)` – Registers a custom grading policy.
- `get_policy(name)` – Retrieves a registered policy.
- `available_policies()` – Lists available policies.

### Creating Upload Files

- `build_upload_plan(roster, sheet, assignment_column, ...)` – Builds a grade upload plan.
- `write_upload_csv(path, plan, ...)` – Writes the upload CSV.
- `write_audit_log(path, plan, ...)` – Writes an audit log.

### Extending Grading Policies

Custom policies can be registered using `register_policy`. A policy receives a `ScoreContext` and returns a `PolicyOutcome` or numeric score.

```python
from gbmerge import register_policy, PolicyOutcome

@register_policy("my_policy")
def my_policy(context):
    # Add custom grading logic here
    return PolicyOutcome(score=0)
```
Example
```python
from gbmerge import MergeJob, load_config

config = load_config()
job = MergeJob(
    roster="roster.csv",
    exports="exports",
    assignment="Assignment 1",
    config=config,
)

job.load()
job.match()
job.score()
plan = job.plan()
job.write(plan, out="upload.csv")
```
Errors
The package defines GbmergeError and specialized exceptions, including ConfigError, RosterError, ExportError, MatchError, PolicyError, and WriteError.

For command-line options, run:
```Bash
gbmerge --help
gbmerge merge --help
```

## Maintainers

This README is maintained by **Shritan Kondaveti** ([skondaveti-sys](https://github.com/skondaveti-sys)) as part of the CS305 README assignment in the **CS305_README** GitHub repository.

## Credits

This repository is based on the original **readme-project-gradebook-merge** project.

Credit goes to the original project author, **Ana**.
