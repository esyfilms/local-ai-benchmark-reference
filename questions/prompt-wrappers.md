# Prompt construction

## Reasoning numeric

Append this suffix after two newlines:

Work it out briefly. On the last line put one signed integer, decimal, or plain fraction, expressed in the units requested by the question but without a unit label (for example, FINAL: -3/4).

## Multiple choice

Append this suffix after two newlines:

Work it out briefly. On the last line put one option letter only (for example, FINAL: C).

## Coding

Prepend: `Implement this Python task. Use Python standard library only, with no file/network access. Return only complete Python source defining {entry_point} (include its def line).` followed by two newlines and the upstream prompt. Use frozen task IDs and verify SHA-256.

The published task index contains every selected question ID, source URL and recorded hash. Original third-party question text remains available at its upstream source under its own terms; this reference deliberately does not mirror the external question banks.
