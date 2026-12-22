<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Tugasin: task list with Riverpod and SQLite

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![Riverpod](https://img.shields.io/badge/Riverpod-0B7285?style=flat-square)](#tech-stack)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)](#tech-stack)

Tugasin is a to-do app that stores tasks in SQLite. Tasks have a title, category, date, time and notes, appear by date on the home screen and can be marked complete or deleted.

**Product form:** a mobile app for Android and iOS that works offline. It is a learning project.

## Table of contents

- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Background

This project practises a layered Flutter app, with a data source, repository and Riverpod providers, on top of a simple to-do domain. go_router handles navigation and flex_color_scheme the theme.

## Features

**Tasks**
- Create a task with title, category, date, time and notes.
- Home screen grouped by the selected date.
- Mark a task complete or delete it, with confirmation.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter screens<br/>go_router"]
    S --> P["Riverpod providers"]
    P --> R["Task repository"]
    R --> Q[("SQLite on the phone")]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |
| State management | Riverpod |
| Navigation | go_router |
| On-device storage | sqflite (SQLite) |
| Data models | Equatable |
| Interface | flex_color_scheme, Google Fonts, intl |

## Testing

No project tests yet.

## Status

A learning project that works offline. There are no reminders or sync.

## Getting started

### Requirements

- Flutter 3.10 or a later 3.x release (Dart SDK `>=3.0.2 <4.0.0`)

### Run

```bash
git clone https://github.com/Rizky28eka/tugasin.git
cd tugasin
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
