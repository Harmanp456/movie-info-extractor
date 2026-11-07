# Movie Info Extractor

Movie Info Extractor is a focused project for collecting and presenting useful information about films. The `cineSum` directory contains the project implementation and provides a compact place to experiment with movie data, extraction, and summaries.

## Project goals

- Extract useful movie metadata from source content
- Turn unstructured information into readable summaries
- Keep the extraction workflow reproducible and easy to extend
- Separate the application from future data sources and presentation layers

## Repository layout

```text
cineSum/       Movie extraction and summarization project
README.md      Project documentation
```

## Getting started

```bash
git clone https://github.com/Harmanp456/movie-info-extractor.git
cd movie-info-extractor
cd cineSum
```

Follow the setup instructions inside `cineSum` for its runtime and dependencies. Keep external API keys and private datasets in environment variables or local configuration files, never in commits.

## Suggested workflow

1. Choose a movie source or input sample.
2. Run the extraction workflow.
3. Inspect the normalized metadata and generated summary.
4. Add a regression sample when fixing an extraction edge case.

## Contributing

Prefer small, testable extraction steps over a single opaque parser. Document source assumptions, handle missing fields explicitly, and include representative examples for new formats.
