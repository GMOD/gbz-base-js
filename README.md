# @gmod/gbz-base

[![NPM version](https://img.shields.io/npm/v/@gmod/gbz-base.svg?style=flat-square)](https://npmjs.org/package/@gmod/gbz-base)
![Build Status](https://img.shields.io/github/actions/workflow/status/GMOD/gbz-base-js/push.yml?branch=main)

A TypeScript reader for [gbz-base](https://github.com/jltsiren/gbz-base)
pangenome databases (`.gbz.db`), as a JavaScript library and a command-line
program that runs the same queries. The reader fetches only the pages a query
touches, so it can query a multi-gigabyte database on a web server through range
requests.

GMOD's graph viewers now read pangenome regions from
[gfa-to-tabix](https://github.com/GMOD/gfa-to-tabix) walk files, and our work on
serving pangenome graphs goes there.
[Comparison with gbz-base](https://github.com/GMOD/gfa-to-tabix/blob/main/docs/comparison.md)
covers how the two differ.

## Library

```bash
npm install @gmod/gbz-base
```

```ts
import { RemoteFile } from 'generic-filehandle2'
import { GBZBase } from '@gmod/gbz-base'

const db = await GBZBase.open({
  source: new RemoteFile('https://example.org/graph.gbz.db'),
})
const window = { path: 'GRCh38#0#chr6', start: 31500000, end: 31501000 }

// one alignment record per haplotype crossing the window
const alignments = await db.getAlignments(window)

// the same window as a graph, one subgraph per path fragment it overlaps
const [subgraph] = await db.getSubgraphs(window)
const gfa = await subgraph?.toGFA()
```

Upstream's `gbz-base construct` builds the database from a `.gbz` file.

## Command line

`gbz-base-query` takes the flags of upstream's `gbz-base query`, reads a local
file or a URL, and prints JSON, GFA or PAF.

```bash
npx -p @gmod/gbz-base gbz-base-query https://example.org/graph.gbz.db \
  --sample GRCh38 --contig chr6 --interval 31500000..31501000 --alignments
```

`npm install -g @gmod/gbz-base` puts `gbz-base-query` on your PATH.

## Haplotype index

Without a haplotype index, gbz-base queries return each walk as `unknown#N`.
[gbz-haplotype-index](https://github.com/GMOD/gbz-haplotype-index)
(`cargo install gbz-haplotype-index`) writes a file alongside the `.gbz.db` that
names every haplotype's walk and holds an [overview](docs/api.md#overview) of
every haplotype for views of megabases or a whole chromosome. Pass it to
`GBZBase.open` as `haplotypeIndex`, or to `gbz-base-query` as
`--haplotype-index`.

## Docs

- [Library API](docs/api.md): options, output formats and errors
- [Command line](docs/cli.md): every flag with its library equivalent
- [Alignment records](docs/alignments.md): the record fields, and
  haplotype-to-haplotype PAF
- [The haplotype index](https://github.com/GMOD/gbz-haplotype-index/blob/main/docs/haplotype-index.md):
  the tables and how a query uses them
- [Snarls](docs/snarls.md): `contained` and `overlapping` subgraph queries
- [Contents and limitations](docs/contents-and-limitations.md): what a GBZ holds
  and what the reader reads from it
- [How a query flows](docs/dataflow.md): the steps of a query
- [Performance](docs/performance.md): where a query spends its time
- [Optimizations](docs/optimizations.md): design choices and the measurements
  behind them
- [Internals](docs/internals.md): reading SQLite and GBWT records directly

## See also

The project started at the MemPanG 26 hackathon.

- [jbrowse-plugin-graphgenomeviewer](https://github.com/GMOD/jbrowse-plugin-graphgenomeviewer):
  JBrowse 2 plugin that browses these graphs by locus, drawn as Bandage or as a
  tube map
- [GMOD/BandageJS](https://github.com/GMOD/BandageJS): standalone page that
  draws GFA and gbz-base graphs with Bandage's layout code
- [@jbrowse/bandage-core](https://github.com/GMOD/bandage-core): Bandage layout
  and drawing engine
- [@jbrowse/tubemap-core](https://github.com/GMOD/tubemap-core):
  sequenceTubeMap's layout, without the DOM
- [haplotubemap](https://github.com/cmdcolin/haplotubemap): our fork of the tube
  map app
- [Pangenome tutorials on jbrowse.org](https://jbrowse.org/jb2/docs/tutorials/#pangenomes)

## License

MIT © [Colin Diesh](https://github.com/cmdcolin)
