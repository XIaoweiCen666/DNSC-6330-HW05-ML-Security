# DNSC 6330 – Homework 05: ML Security and Abuse Pathways

## Overview
This project implements adversarial machine learning attacks on the COMPAS dataset, including:
- PGD evasion attack
- Label-flip poisoning attack
- Membership inference attack

## Contents
- HW05.ipynb: Full implementation and experiments
- HW05_Report.pdf: 2-page analysis report

## Key Findings
- LR is highly vulnerable to PGD attacks, while GBT is robust
- Poisoning attacks create a stealth zone where fairness degrades without affecting AUC
- PSI monitoring fails to detect label-based attacks
- Membership inference attacks are ineffective (MI AUC ≈ 0.5)
