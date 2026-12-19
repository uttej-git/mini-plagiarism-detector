# Mini Plagiarism Detection System

A single-file, client-side web application for comparing a reference document against a suspect submission using classic text-processing, hashing, pattern-matching, and dynamic programming algorithms.

## Features

- Document Input & Reset: Paste text directly or upload .txt files for both the reference and suspect documents, with live word counts and a Clear / Reset action.
- Configurable Parameters: Adjust word shingle size (k-grams) and hash table capacity (M).
- Composite Similarity Score: Combines shingle overlap (60%) and word-level Longest Common Subsequence coverage (40%) with risk badges.
- Highlighted Diff View: Highlights matching k-grams across normalized source and suspect texts and lists clickable matched phrases.
- Hash Table Inspector: Compares Linear Probing (probe counts and clustering) against Separate Chaining (bucket chains), tracking load factor (alpha) and collisions.
- Pattern Matching Workbench: Runs KMP (LPS table) and Boyer-Moore (bad-character table) on matched or custom query phrases, comparing match indices, shifts, and comparisons.
- LCS Alignment View: Reconstructs the common word subsequence and renders a live DP matrix slice.
- Print / Save Report: Includes print-friendly styling for exporting reports as PDF.

## Project Structure

    .
    ├── index.html    # Complete standalone UI, styling, and algorithm implementations
   

## Running Locally

No build step, dependencies, or backend server are required.

1. Open index.html directly in any modern browser, or
2. Serve the folder locally:

    python -m http.server 8000

Then visit http://localhost:8000.

## Deployment (Git + Vercel)

1. Commit index.html and README.md to your main branch.
2. Import the repository in Vercel with default static settings (no build command or output directory required).
3. Push to main to trigger automatic redeploys.

## Limitations

- Operates on normalized lexical tokens rather than semantic or embedding-based paraphrase detection.
- Designed for small-to-medium interactive comparisons in the browser rather than large-scale corpus indexing.
