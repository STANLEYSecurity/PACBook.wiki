Purges duplicate translation units from an XLIFF file.

## Parameters

None.

## Input

An XLIFF document.

## Output

An XLIFF document.

## Description

This is a deterministic deduplication; the stylesheet checks for translation units with duplicate IDs, keeps the first and discards any others.