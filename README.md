# arxiv-search

An MCP server written in Rust that searches arXiv and returns paper text that is cleaned and cut into chunks for a language model.

## Status

Early (version 0.1.0). The native crate is marked `publish = false` because a dependency comes from git, so it is not on crates.io. Build from a clone. The commands below were not run for this README, so treat them as not verified here.

## What it does

An MCP client (for example a coding agent) can call five tools. `search` queries the arXiv API with arXiv query syntax, date, category and sort filters. `retrieve_paper` downloads one paper from arXiv, drops the reference list, converts it to markdown with the math kept as TeX, and splits it into chunks. `execute` fetches abstracts, full text, citations or recommendations for a paper. `ingest_corpus` stores a batch of papers in a local SQLite database, and `hdrr` then searches that database in two steps: first it picks the relevant documents, then it searches chunks inside them.

The code has three crates. `crates/core` does the parsing, conversion and chunking. `crates/native` is the local server (stdio or HTTP/SSE). `crates/worker` is a Cloudflare Worker version with the same tools. Fetched pages are cached in the operating system cache directory and old files are pruned.

On a comparison with `arxiv-mcp-server` 0.7.2, using 8 papers over MCP stdio, the first request for 7 papers took 4.1 s against 12.2 s, and peak memory was 23-25 MiB against 81-432 MiB. Method, charts and a reproduction command are in [benchmarks/README.md](benchmarks/README.md). The figures are from one machine.

## Quick start

```sh
cargo run -p arxiv-search-rs-mcp -- --stdio
cargo run -p arxiv-search-rs-mcp -- --host 127.0.0.1 --port 3000
```

The first line serves MCP on stdio. The second serves it over HTTP at `/mcp`. To build a binary, run `cargo build --release -p arxiv-search-rs-mcp`. The binary is named `arxiv-search-mcp`. Point your MCP client at it with the argument `--stdio`.

Example `search` arguments: `{"q":"ti:attention AND au:vaswani","n":5,"sort":"relevance"}`. Example `retrieve_paper` arguments: `{"paper_id":"1706.03762","chunk_chars":4000,"chunk_overlap":200}`.

Environment: `SEMANTIC_SCHOLAR_API_KEY` raises the rate limit for citations and recommendations. `HOST`, `PORT` and `RUST_LOG` set the bind address, port and log filter.

For the Worker, `cd crates/worker && cargo check --target wasm32-unknown-unknown`. `wrangler.toml` is set up for `worker-build`.

## Scope and non-goals

- It reads public arXiv content. It does not host papers or give legal advice about their licences.
- The `hdrr` search uses TF-IDF vectors in SQLite. It is not a hosted vector database.
- No retrieval-quality figure is claimed here. The benchmark above measures speed, memory and size, not answer quality.

## Licence

MIT. See `LICENSE`.

## Attribution

The retrieval design follows two papers: hierarchical text segmentation (arXiv:2507.09935) and Hybrid Document-Routed Retrieval (arXiv:2603.26815). PDF text comes from the `pdf-inspector` crate by Firecrawl. The speed comparison is against `arxiv-mcp-server` by blazickjp.

## Security contact

See `SECURITY.md`. Report privately by email to the address in that file, or by opening a draft security advisory on GitHub. Do not open a public issue.
