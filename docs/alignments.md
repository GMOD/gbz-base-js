# Alignment records

`getAlignments` returns one record each time a haplotype crosses the window,
aligned to the reference path you queried.

```ts
for (const alignment of alignments) {
  const { refStart, refEnd, strand, cigar } = alignment
  if (alignment.resolved) {
    console.log(alignment.label, alignment.hapStart, alignment.hapEnd)
  }
}
```

| field                 | meaning                                                                             |
| --------------------- | ----------------------------------------------------------------------------------- |
| `refStart` / `refEnd` | span on the reference, from the first aligned base to the last                      |
| `cigar`               | alignment to the reference                                                          |
| `strand`              | `-` when the haplotype runs opposite to the reference                               |
| `path`                | the walk as node handles                                                            |
| `weight`              | the number of identical walks merged into the record, with `haplotypes: 'distinct'` |
| `start`               | GBWT position of the walk's start, stable across refetches                          |
| `resolved`            | `true` when the library found the haplotype of the walk in the haplotype index      |

A resolved record also has `name` (a `PathName`), `label` (such as
`HG02723#1#JAHEOU010000100.1[4392999-4393486]`), `pathHandle`, and
`hapStart`/`hapEnd` in the haplotype's coordinates.

As a type:

```ts
type HaplotypeAlignment = {
  strand: '+' | '-'
  refStart: number
  refEnd: number
  cigar: string
  weight: number | undefined
  path: number[] // GBWT handles: 2 * nodeId forward, 2 * nodeId + 1 reverse
  start: { node: number; offset: number }
} & (
  | {
      resolved: true
      name: {
        sample: string
        contig: string
        haplotype: number
        fragment: number
      }
      label: string // e.g. HG02723#1#JAHEOU010000100.1[4392999-4393486]
      pathHandle: number
      hapStart: number
      hapEnd: number
    }
  | { resolved: false }
)
```

## Joined pieces

A haplotype can leave the subgraph and come back, for example through an
insertion longer than `context`. The library joins the two pieces into one
record when they are consecutive, on the same strand and in order on both paths,
and writes the sequence between them as an insertion and a deletion.

The library aligns pieces that overlap on the reference again as one walk, with
the haplotype's bases outside the subgraph as an insertion between them. They
overlap when the first piece's tail passes a node that the reference visits past
the point where the second piece aligns. At GSTM1 on HPRC v2.1, HG03041#2
replaces 18,445 bp of GRCh38 with an 18,445 bp copy of GSTM1, and at `context`
1000 the library returns that as one record with the deletion and the insertion.
The library keeps the pieces as separate records when an inversion lies between
them, or when a piece keeps less than half of its matched bases in the joint
alignment, as the second pass of a collapsed repeat does.

## The CIGAR

The CIGAR is a node-length-weighted longest common subsequence of the walk and
the reference path, as upstream computes it. Between shared nodes, the library
matches any common prefix and suffix, then scores the rest with vg's parameters.

## One haplotype against another

`subgraph.pairAlignments({ target, query })` aligns two haplotypes to each
other, comparing bases. The reference path can be the target or the query.
Without `query`, `pairAlignments` aligns every other identified walk to the
target. The function needs the haplotype index, because it selects walks by
haplotype name.

```ts
const target = { sample: 'HG02004', haplotype: 2 }
for (const r of subgraph.pairAlignments({ target })) {
  console.log(
    r.query,
    r.queryStart,
    r.queryEnd,
    r.strand,
    r.targetStart,
    r.cigar,
  )
}
```

A record is the best-scoring chain of runs of shared nodes, chained the way
minimap2 chains seeds. The library aligns the bases between two runs globally,
with vg's scores (match 1, mismatch -4, gap -6 and -1 per extra base). Where the
bases between two runs are long on both walks, the library chains shared 15-mers
first, which also finds inversions. Each base aligns in at most one record.

| field                       | meaning                                      |
| --------------------------- | -------------------------------------------- |
| `queryStart` / `queryEnd`   | span in the query haplotype's coordinates    |
| `targetStart` / `targetEnd` | span in the target haplotype's coordinates   |
| `cigar`                     | `=`, `X`, `I` and `D`, read along the target |
| `matches`                   | matching bases                               |
| `sharedBases`               | matching bases on nodes both walks visit     |

| option   | meaning                                                                              |
| -------- | ------------------------------------------------------------------------------------ |
| `maxGap` | the most bases a record may skip on nodes only one walk visits, unlimited by default |
| `bases`  | `false` writes the sequence between shared nodes as `I` and `D`                      |

## Walks from another source

The package also exports the function underneath, `pairAlignments`, which takes
two walks as arrays of handles and needs no database. With `bases: false` it
reads only each node's length, so a reader holding walks and node lengths from
another format can pass a `sequenceOf` that returns a string of that length:

```ts
import { encodeNode, pairAlignments, pairCigar } from '@gmod/gbz-base'

const chains = pairAlignments({
  query: [1, 3, 4].map(id => encodeNode(id, 'forward')),
  target: [1, 2, 4].map(id => encodeNode(id, 'forward')),
  sequenceOf: id => 'N'.repeat(lengthOf(id)),
  bases: false,
})
console.log(chains.map(chain => pairCigar(chain.edits)))
```

Coordinates count from each walk's first base.

`weightedLcs(a, b, weight)` is the step underneath the reference alignment: the
heaviest common subsequence of two walks' handles, as index pairs and their
total weight, where `weight` gives a handle's node length. Unlike
`pairAlignments` it also matches nodes a walk visits more than once.

`pairAlignments` and `weightedLcs` are also exported on their own, as
`@gmod/gbz-base/pairAlignment` and `@gmod/gbz-base/lcs`. A bundle that imports
them from there leaves out the database reader, which the package root pulls in.

## PAF output

The command line prints `pairAlignments` records as PAF, with `sharedBases` as
the tag `ns:i:`. `--against HAP` aligns every walk to one haplotype, and
`--stack A,B,C` aligns each haplotype to the next, which are the pairs a stacked
synteny view draws.

```bash
gbz-base-query graph.gbz.db --haplotype-index index.db --sample GRCh38 --contig chr6 \
  --interval 31940000..32090000 --context 0 \
  --stack 'HG01978#2,HG02004#2,GRCh38#0,HG02818#1,HG00146#1' --contig-lengths lengths.tsv
```

`--contig-lengths` takes a chrom.sizes or `.fai` file for PAF columns 2 and 7.
`--no-bases` and `--max-gap` set `bases: false` and `maxGap`.
