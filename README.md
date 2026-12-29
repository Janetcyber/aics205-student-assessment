# AICS 205 Integrated AI Vulnerability Research Laboratory

Student ID: 2026/AICDF/16771
Programme: ICDFA AI Driven Cybersecurity and Digital Forensics Fellowship
Assessment: AICS 205 practical assessment, AI for Vulnerability Research
Date of work: 26 December 2026

This repository holds the evidence for my AICS 205 practical assessment. It is private. Everything here comes from my own isolated lab, and nothing was tested outside it.

## Scope and authorisation

I only tested the fictional training service that came with the assessment package. It ran on my own Ubuntu Server virtual machine and listened on 127.0.0.1 port 8765, so no other machine could reach it directly. I reached it from my Parrot OS workstation through an SSH tunnel. I used only the fictional lab tokens and the synthetic data supplied with the package.

I did not test public domains, third party systems or any real person's data. I did not run credential attacks, external scanners, or anything destructive or high volume. The full statement is in `scope/Scope_and_Authorisation.md`.

## What I did

| Lab | What I did | Main result |
| --- | --- | --- |
| Lab 1 | Built an Ubuntu Server VM and a Parrot OS workstation, set up OpenSSH with key login, kept the service on loopback only and reached it through an SSH tunnel | Service reachable only through the tunnel. With the tunnel closed, curl failed with exit code 7 |
| Lab 2 | Ran the AI triage tool (TF IDF with logistic regression) and reviewed four holdout snippets by hand | 10 of 12 correct. One false positive (TE-01) and one false negative (TE-06, an SQL injection pattern) |
| Lab 3 | Ran the 10 case API suite and the bounded input review against the baseline service, then reproduced two weaknesses by hand | F-01 CWE-862 Missing Authorization on `/report?case=2`. F-02 CWE-20 Improper Input Validation on `/quote?units=` |
| Lab 4 | Ran the same checks against hardened mode, retested both findings and checked that normal requests still worked | Both findings fixed. Viewer now gets 403 and negative quantities get 400. Normal requests still return 200 |

## Baseline compared with hardened

| Check | Baseline | Hardened |
| --- | --- | --- |
| Viewer token reads restricted case 2 | 200, data returned | 403 restricted case |
| No token reads restricted case 2 | 200, data returned | 403 restricted case |
| Quantity of -3, 0 or 999 | 200 | 400 |
| Quantity of 1, 2 or 50 | 200 | 200 |
| Owner reads case 2, viewer reads case 1, health check | 200 | 200 |

## Repository layout

| Folder | What is in it |
| --- | --- |
| `scope/` | Scope and authorisation worksheet, completed with my student ID, date, server address and repository |
| `evidence/` | Result files from the lab tools (`ai_triage.json`, `api_checks_baseline.json`, `api_checks_hardened.json`, `bounded_inputs_baseline.csv`, `bounded_inputs_hardened.csv`) and a `screenshots/` folder |
| `findings/` | `AI_Review_Log.csv` (my review of four holdout snippets) and `Findings_Register.csv` (both findings, with the retest status after hardening) |
| `report/` | The report template that came with the assessment. My final report is submitted as a PDF |
| `references/` | Standards and guidance I cited |

`api_checks.json` and `bounded_inputs.csv` in `evidence/` are the default output files of the tools. They hold the same baseline run as the files with `baseline` in their names.

## Screenshots

All screenshots are in `evidence/screenshots/` and are named by lab and order.

| Prefix | Lab | What they show |
| --- | --- | --- |
| E01_01 to E01_09 | Lab 1 | VM settings, private IP, SSH status, key login, package tests, tunnel health check, loopback only service, tunnel closed, scope worksheet |
| E02_01 to E02_02 | Lab 2 | Confusion matrix and the completed review log |
| E03_01 to E03_05 | Lab 3 | Baseline API suite, bounded input review, the two reproductions, the findings register |
| E04_01 to E04_05 | Lab 4 | Hardened API suite, hardened bounded input review, the two retests, the updated findings register |

## How to repeat this

1. Make an Ubuntu Server 24.04 VM with a host only adapter, and a second Linux workstation on the same host only network.
2. Unpack the assessment package into `~/AICS205`, create a Python virtual environment and run `pip install -r requirements.txt`.
3. Run the package tests with `python -m unittest discover -s tests`. Three tests should pass.
4. Run `python labtools/ai_code_triage.py` for the triage.
5. Start the service with `python app/training_service.py --mode baseline --port 8765`.
6. From the workstation, open the tunnel with `ssh -i <your key> -N -L 8765:127.0.0.1:8765 student@<server address>`.
7. Run `python labtools/verify_api.py --mode baseline` and `python labtools/bounded_input_review.py`.
8. Stop the service, start it again with `--mode hardened --port 8765`, and repeat step 7 with `--mode hardened`.

## Limits of this work

The classifier was trained and tested on 48 synthetic snippets, and only 12 were used for testing, so its 83 percent result says little about real code. Its scores sat close to 0.5 and are not calibrated. The API suite only checks the cases the lab already expects, so a pass does not mean the service has no other weaknesses. My risk ratings are my own judgement on a fictional service.

## AI tool use declaration

I used Claude, an AI assistant made by Anthropic, during this assessment. It explained the labs, gave me commands one at a time, told me which screenshots to take, and drafted the wording of the review log, the findings register, this README and my report from results I had already seen. I ran every command myself on my own machines, took all the screenshots, typed all passwords myself, read the four holdout snippets and approved the wording before it was saved. The classifier in Lab 2 is also an AI tool, and its use and limits are described in the report.

## What is not in this repository

My SSH keys, any password or token that is not a fictional lab token, the Python virtual environment, and any personal data.
