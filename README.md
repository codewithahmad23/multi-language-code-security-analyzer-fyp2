<div align="center">

# Multi-Language Code Security and Quality Analyzer

**A Local Static Application Security Testing (SAST) & Code Quality Portal**

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Django REST](https://img.shields.io/badge/Django%20REST-Framework-092E20?logo=django&logoColor=white)](https://www.django-rest-framework.org/)
[![React](https://img.shields.io/badge/React-Vite-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15%2B-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![SRS Version](https://img.shields.io/badge/SRS-v1.1%20Complete-success)](#documentation)

</div>

---

## Academic Information

| Attribute | Details |
| :--- | :--- |
| **Project Title** | Multi-Language Code Security and Quality Analyzer |
| **Student Name** | Muhammad Ahmad |
| **Roll Number** | `F23BINFT1E02015` |
| **Program** | BS Information Technology (7th Semester — Final Year Project) |
| **Supervisor** | Mr. Omer Riyaz |
| **Department** | Department of Information Technology, Faculty of Computing |
| **University** | The Islamia University of Bahawalpur (IUB) |

---

## Overview

Web applications developed in **Python** and **JavaScript/React** frequently accumulate security vulnerabilities and maintainability debt during active development. Executing untrusted student or team archives to test them dynamically poses security and environment-setup risks.

The **Multi-Language Code Security and Quality Analyzer** solves this through **100% local static analysis**—uploaded `.zip` archives are parsed into Abstract Syntax Trees without executing a single line of target code or sending source code to external cloud/AI services.

---

## System Architecture & Workflow

```text
[ React (Vite) Client ]  ──(JWT / REST API)──▶  [ Django REST Framework ]
                                                            │
                                                            ▼
                                                [ Hardened Zip Ingestion ]
                                                 (20 MB / SHA-256 / Safe)
                                                            │
                                                            ▼
                                              [ Background Scan Worker ]
                                                ├── Python ast Parser (.py)
                                                └── tree-sitter Parser (.js/.jsx)
                                                            │
                                                            ▼
                                            [ Security & Quality Rule Engine ]
                                                            │
                                                            ▼
                                       [ PostgreSQL 15+ ] ──▶ [ PDF / JSON / SARIF ]
