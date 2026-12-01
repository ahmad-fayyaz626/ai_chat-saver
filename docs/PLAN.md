# ChatGPT release plan

| Phase | Acceptance evidence |
| --- | --- |
| Conversation model | Versioned schema, selectable branches, fidelity counts, schema and round-trip tests. |
| ChatGPT extraction | Structured conversation and DOM fallbacks, explicit completeness warnings, source inspection and runnable fixtures. Markdown and standalone HTML preserve rich content. |
| Print and Word | Print preview with embedded fonts and selectable text. DOCX package contains native paragraphs, headings, tables, links and equations where supported. Inspect generated files. |
| Export workspace | All launch paths lead to the same preview. Accessible controls change selections, themes, language and print layout. |
| Archives | Local export-data import, selected conversations and indexed batch downloads. No chat storage. |
| Release | Rebuild both browser packages, exercise the installed extension, audit dependencies and record gaps before publishing store claims. |

Other platforms follow user acceptance of the ChatGPT edition. Each milestone has its own Git commit.
