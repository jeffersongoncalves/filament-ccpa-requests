# Changelog

All notable changes to this project will be documented in this file.

## 2.0.1 - 2026-12-01

### Fixed

- Filament's `TextInput` now validates `string`: the slug generated from the name is a plain string (`Str::slug()` instead of a `Stringable`), and the verify action prefills `subject_id` as a string. Editing records / verifying requests no longer fails validation.

## 2.0.0 - 2026-11-17

First release of filament-ccpa-requests, the Filament panel for consumer requests to know, delete and correct from laravel-ccpa-requests: confirm receipt within 10 business days, verify, fulfil (JSON export or deidentification), complete, deny and extend the 45-day deadline once by 45 days.

## [Unreleased]
