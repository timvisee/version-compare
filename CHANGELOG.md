# Changelog

## Unreleased

- Make the default version ordering a total order, so sorting versions no longer panics: text sorts before numbers, and numbers above `i32::MAX` compare by numeric value

## 0.2.2 (2026-12-16)

- Respect `max_depth` when a part is split into a number and text, such as `1a`
- Fix quadratic parse time for parts with a long run of digits

## 0.2.1 (2025-10-31)

- Hide `cfg(tarpaulin)` warning during compilation

## 0.2.0 (2024-03-16)

- Add manifest option to use GNU based ordering
- Implement from trait for ordering, deprecate from_ord
- Bump MSRV to 1.56.0
- Bump Rust edition to 2021

## 0.1.1 (2022-11-10)

- Prevent panic when parsing a number-string part having a number that doesn't
  fit the `i32` type.

## 0.1.0 (2021-10-14)

- Refactor crate to follow the latest Rust conventions
