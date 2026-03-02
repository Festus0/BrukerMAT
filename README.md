# BrukerMAT

A lightweight MATLAB helper package for **reading Bruker ParaVision data (including `2dseq`) into MATLAB**.

It’s intended to make it painless to:
- locate a ParaVision scan folder
- read the binary `2dseq`
- parse key acquisition/reconstruction parameters (e.g. `method`, `acqp`, `visu_pars`)
- return a MATLAB array with reasonable metadata

> Source archive: `src/pvmatlab-BRKR-0099790.zip`

## Repo layout

- `src/unpacked/` – the original package contents (unmodified)
- `docs/` – user manuals (if present)
- `examples/` – example scripts (if detected)

## Quick start

1) Add the package to your MATLAB path:
```matlab
addpath(genpath(fullfile(pwd, 'src', 'unpacked')));
```

2) Open the included example/manual (if present):
- Manual: `docs/`
- Examples: `examples/`

## Notes for ParaVision users

A typical PV scan folder contains:
- `2dseq` (image data)
- `method`, `acqp` (sequence + acquisition parameters)
- `pdata/1/visu_pars` (reconstruction parameters)

This repo keeps the original vendor-style layout in `src/unpacked` to avoid breaking paths.

## License

MIT (see `LICENSE`).
