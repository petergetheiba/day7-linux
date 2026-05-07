# Day 7 - Pipes & Redirection

## Author
**Peter Kamanda** | Veterinarian → Data Engineer in Progress
📍 Nairobi, Kenya 
🐾 Documenting my journey daily — Linux, Git & real mistakes
🔗 GitHub: github.com/petergetheiba

## What I Learned
- `|`        — pipe output of one command into the next
- `>`        — redirect output to a file (overwrites)
- `>>`       — redirect output to a file (appends)
- `<`        — read input from a file
- `2>`       — redirect error messages to a file
- `2>&1`     — redirect both output and errors together
- `tee`      — send output to screen AND file simultaneously
- `/dev/null`— discard output silently


## Why Pipes & Redirection Matter to a Data Engineer
The word "pipeline" in data engineering comes directly
from this concept. Every | symbol is a pipe. Every time
data flows from one stage to the next in a production
system — that is a pipe.
## Why Pipes & Redirection Matter to a Data Engineer
The word "pipeline" in data engineering comes directly
from this concept. Every | symbol is a pipe. Every time
data flows from one stage to the next in a production
system — that is a pipe.

Linux pipe:
cat raw.csv | tr -d '\r' | sed 's/Dog/dog/g' | sort > clean.csv
Real DE pipeline:
S3 bucket → Spark → dbt → Snowflake → Dashbord 

## Operators I Practiced

### | Pipe
```bash
cat patients.csv | grep "dog"              # filter dogs
cat patients.csv | sort | uniq -c         # sort and count
cut -d',' -f3 file.csv | sort | uniq -c  # species count
```

### > Redirect Output (overwrite)
```bash
grep "dog" patients.csv > dogs.csv        # save filtered data
ls -l > directory_list.txt               # save directory listing
```

### >> Append to File
```bash
echo "Pipeline started" >> pipeline.log  # add to log
date >> pipeline.log                     # log timestamp
```

### < Read From File
```bash
tr 'A-Z' 'a-z' < patients.csv           # feed file as input
wc -l < patients.csv                    # count lines from file
```

### 2> Redirect Errors
```bash
cat missing.csv 2> errors.log           # save error to file
chmod 000 locked.csv 2> errors.log     # capture permission error
```

### 2>&1 Redirect Everything
```bash
./pipeline.sh > run.log 2>&1           # log all output and errors
```

### tee — Output to Screen AND File
```bash
cat patients.csv | tee backup.csv      # view and save simultaneously
./pipeline.sh | tee pipeline.log       # run and log at same time
```

### /dev/null — Discard Output
```bash
./pipeline.sh > /dev/null 2>&1        # run silently
grep "x" missing.csv 2> /dev/null    # hide error messages
```

## What I Built
A complete multi-stage veterinary data pipeline with
logging — using only pipes and redirection operators.

### Pipeline Architecture
raw_patients.csv
│
▼ Stage 1: Inspect
│ → count records
│ → read header
│
▼ Stage 2: Clean
│ → tr lowercase
│ → sed fix header
│ → save cleaned.csv
│
▼ Stage 3: Filter
│ → awk $3=="dog"  → dogs.csv
│ → awk $3=="cat"  → cats.csv
│ → awk $5=="sick" → sick_animals.csv
│ → awk $5=="healthy" → healthy_animals.csv
│
▼ Stage 4: Report
→ tee output/report.txt
→ species breakdown
→ status breakdown
→ heavy animals
→ average weight
→ logs/pipeline.log

## Project Structure
day7-linux/
├── data/
│   └── raw_patients.csv       # original raw dataset
├── output/
│   ├── cleaned.csv            # standardised data
│   ├── dogs.csv               # filtered dogs only
│   ├── cats.csv               # filtered cats only
│   ├── sick_animals.csv       # sick animals only
│   ├── healthy_animals.csv    # healthy animals only
│   └── report.txt             # final pipeline report
├── logs/
│   └── pipeline.log           # full pipeline execution log
└── README.md                  # documentation

## Pipeline Results
Total animals       : 10
Dogs                : 6
Cats                : 4
Healthy animals     : 6
Sick animals        : 4
Heavy animals >10kg : 5
Average weight      : 10.1 kg

## Key Insight from Today
The most important operator combination I learned:

./pipeline.sh > output.log 2>&1

```bash
This single line runs a pipeline script and captures
EVERYTHING — normal output and errors — into one log
file. In production data engineering, pipelines run
automatically overnight on scheduled jobs. You wake up
in the morning and check this log to know if everything
worked or what failed. This is how real DE monitoring
starts.

## Bugs I Found and Fixed
| Bug | Root Cause | Fix |
|---|---|---|
| wc -l showed 11 instead of 10 | wc -l counts header row | Use `awk 'NR>1' \| wc -l` |
| Species breakdown showed "1 Species" | cut \| uniq included header | Use `awk -F',' 'NR>1 {print $3}'` |
| grep "dog" returned 5 not 6 | grep matches anywhere in row | Use `awk '$3=="dog"'` for exact column match |
| Sick animals showed 3 not 4 | Same grep partial match issue | Use `awk '$5=="sick"'` for exact match |
| Two Stage 4 labels in log | Duplicate echo statement | Removed duplicate, kept one clean label |

## The Vet Meets Data Engineering Angle
In veterinary practice, a disease investigation follows
stages — suspect, confirm, contain, report. You cannot
skip stages and you must log every step for accountability.

Today I built the exact same thing in Linux:
Stage 1 → Stage 2 → Stage 3 → Stage 4 → Log

The pipeline log (logs/pipeline.log) is my accountability
record — it shows exactly what ran, when it ran, and what
it produced. If something goes wrong I check the log first.

That is not just Linux. That is how every production
data pipeline in the world operates.

## Days 5, 6 and 7 — The Complete Picture
Day 5 → Find and filter
grep, cut, sort, uniq
Day 6 → Transform and reshape
awk, sed, tr, paste
Day 7 → Connect and automate
pipes, redirection, logging
Together → A complete data engineering
workflow entirely in Linux

## Mistakes I Made & Fixed
| Mistake | What Happened | Fix |
|---|---|---|
| `grep "dog"` for filtering | Partial match — missed records | Use `awk -F',' '$3=="dog"'` |
| `wc -l` without NR>1 | Header counted as a record | Always `awk 'NR>1' \| wc -l` |
| Duplicate Stage 4 label | Log looked unprofessional | Removed duplicate echo |
| `echo > log` instead of `>>` | Overwrote previous log entries | Always `>>` for logs never `>` |

## My Background
Veterinarian transitioning into Data Engineering.
BSc Animal Health, Production & Processing — JKUAT.
Currently: ALX Professional Foundations + self-learning Linux.
Running a commercial layer farm of 600 ISA Brown hens.
Documenting my journey daily on TikTok and LinkedIn.

## Resources
- [GitHub Profile](https://github.com/petergetheiba/)
