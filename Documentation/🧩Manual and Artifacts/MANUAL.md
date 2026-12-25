# Time Narratives manual

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

This folder holds narratives. A narrative is a JSON file that tells why a project or a drawing exists. The folder has no program of its own. The Gantt app and the operating system timeline read the files.

## Before you start

- Python 3 with the `jsonschema` package must be installed.
- For the drawing check, use a full checkout of APK.audio.

## The screen

There is no screen. The picture shows the output of the check command.

![Output of `python3 check.py` and the index file](../%F0%9F%93%B8Shots/check-output.png)

## Add a narrative

1. Make a file named `<id>.json` in this folder.
2. Set `"$schema"` to `"narrative.schema.json"`.
3. Set `"id"` to the file name without `.json`.
4. Add `title`, `summary`, `created`, `drawing` and `body`.
5. Run `python3 check.py --write`.
6. Run `python3 check.py`.

Use `null` for `drawing` when there is no drawing.

## Link a narrative to a project

1. Open the project file of the Gantt app.
2. Add the key `"narrative": "<id>"`.
3. Open the project in the Gantt app.
4. Point at the project name to read the title and the summary.

## Fields

| Field | Required | Content |
| --- | --- | --- |
| `id` | Yes | The file name without `.json`. No `/` or `\` |
| `title` | Yes | The title |
| `summary` | Yes | A short statement |
| `created` | Yes | Date as `YYYY-MM-DD` |
| `drawing` | Yes | Path of a drawing under Softapps, or `null` |
| `body` | Yes | List of paragraphs, one or more |
| `formatVersion` | No | Must be 1 when present |
| `example` | No | True for a worked example |
| `note` | No | Text for maintainers |

The schema does not permit other fields.

CAUTION: The file name `the-nightly.json` is used by the Gantt example project. Do not rename it without the project file.

## Troubleshooting

| Problem | Cause | Action |
| --- | --- | --- |
| `FAIL index.json is stale` | A narrative was added or renamed | Run `python3 check.py --write` |
| `id ... is not the file name` | The `id` and the file name differ | Make them equal |
| `drawing ... does not exist` | The path is wrong | Correct the path or use `null` |
| `skip ...: drawing` | The folder is not inside the monorepo | Check again in a full checkout |
| No tooltip in the Gantt app | No `narrative` key, or a wrong id | Check the project file |

## Limits

- The readers show the title, the summary and the drawing. They do not show `body`.
- A missing narrative gives no message.
