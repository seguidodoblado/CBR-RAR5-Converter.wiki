# Product Description

## What is it?

CBR RAR5 Converter is a desktop application for Linux (GTK 4 + PyGObject) that converts `.cbr` files in RAR4
format to RAR5. It's meant for personal use: no server, no accounts, and the whole conversion happens on the
user's own machine.

## Target audience

People with digital comics in `.cbr` packaged with the old RAR4 format who need them in RAR5 — for example to
use them with tools or readers that expect the newer format, or simply to make a collection consistent.

## Problem it solves

Manually converting a `.cbr` from RAR4 to RAR5 means extracting it with `rar x` and repacking it with
`rar a -ma5`, file by file, checking each time that the result is correct and that the original isn't
accidentally overwritten. CBR RAR5 Converter automates that for whole batches:

- Detects the real format from the file's header, not its extension.
- Only touches the ones in RAR4; the rest are skipped.
- Saves the result into a `Corregido` ("Corrected") subfolder, without overwriting the original or an existing
  destination.
- Validates that the generated file has a valid RAR5 header before accepting it.

## What it does NOT do

- It doesn't read the comic or replace a reader.
- It doesn't edit metadata (`ComicInfo.xml`) or rename files: it only changes the internal archive format.
- It doesn't convert between other comic file formats (CBZ, CB7); it only works with `.cbr`.
- It doesn't upload or download anything from the Internet: the whole conversion is local and uses the `rar`
  program installed on the system.

See also: [Technical Specifications](en-01-3-technical-specifications), [Glossary](en-01-8-glossary).
