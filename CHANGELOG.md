# Changelog

[instaparse-bb](https://github.com/babashka/instaparse-bb): Use [instaparse](https://github.com/Engelberg/instaparse) from babashka

## Unreleased

- Ship the pod manifest on the classpath

## 0.0.7

- Bump pod to 0.0.7
- Add `add-line-and-column-info-to-metadata`
- Add `get-failure`
- Fix opts passing in `parser` (e.g. `:output-format :enlive`)
- Support `java.net.URL` for grammars

## 0.0.6

- Bump pod, fixes failure handling ([@cap10morgan](https://github.com/cap10morgan))

## 0.0.5

- expose span function ([@cap10morgan](https://github.com/cap10morgan))

## 0.0.4

- added defparser macro
- support regexes in grammar (by bumping pod to 0.0.4)

## 0.0.3

- Upgrade pod to 0.0.3 ([@judepayne](https://github.com/judepayne))
- Expose new functions `parses` and `transform` ([@judepayne](https://github.com/judepayne))
